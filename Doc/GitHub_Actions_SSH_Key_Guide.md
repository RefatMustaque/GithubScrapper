# GitHub Actions Deployment Setup Guide

How to let GitHub Actions deploy GithubScrapper to an Ubuntu server, using a limited `deploy` user instead of `root`.

The workflow is in [`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml). It runs on pushes to `main`, or manually from the Actions tab.

## Before you start

You need:

- An Ubuntu server you can log in to as an administrator
- The app's folder at `/var/www/GithubScrapper`, containing `AppFiles` and `appsettings.json`
- A systemd service named `GithubScrapper` that runs the app as `www-data`
- The ASP.NET Core 10 runtime on the server

In the commands below, replace `your_server` with the server's address and `admin` with your administrator account.

## 1. Create the deploy user

On the server, as root:

```sh
adduser --disabled-password --gecos "" deploy
```

Give it the app's folder, but leave `AppFiles` and `appsettings.json` alone:

```sh
cd /var/www/GithubScrapper
find . -mindepth 1 -maxdepth 1 ! -name AppFiles ! -name appsettings.json -exec chown -R deploy:deploy {} +
chown deploy:deploy .
chown -R www-data:www-data AppFiles
```

Allow it to restart this one service, and nothing else:

```sh
echo 'deploy ALL=(root) NOPASSWD: /usr/bin/systemctl restart GithubScrapper' > /etc/sudoers.d/deploy
chmod 440 /etc/sudoers.d/deploy
visudo -cf /etc/sudoers.d/deploy
```

If `visudo` reports an error, delete `/etc/sudoers.d/deploy` straight away and try again.

## 2. Create the SSH key

On your own computer, not on the server:

```sh
ssh-keygen -t ed25519 -N "" -C "github-actions-deploy" -f ~/.ssh/githubscrapper_deploy
```

The key has no passphrase because GitHub Actions cannot type one.

## 3. Add the public key to the server

Print the public key on your computer:

```sh
cat ~/.ssh/githubscrapper_deploy.pub
```

On the server, as root, add it with `restrict` in front. This stops the key from opening tunnels or an interactive terminal:

```sh
install -d -m 700 -o deploy -g deploy /home/deploy/.ssh
echo 'restrict PASTE_PUBLIC_KEY_HERE' > /home/deploy/.ssh/authorized_keys
chown deploy:deploy /home/deploy/.ssh/authorized_keys
chmod 600 /home/deploy/.ssh/authorized_keys
```

Test it from your computer. It should print `deploy`:

```sh
ssh -i ~/.ssh/githubscrapper_deploy -o IdentitiesOnly=yes deploy@your_server whoami
```

## 4. Add the GitHub secrets

| Secret | Value |
|---|---|
| `DEPLOY_HOST` | The server's address |
| `DEPLOY_USER` | `deploy` |
| `DEPLOY_SSH_KEY` | The private key |
| `DEPLOY_KNOWN_HOSTS` | The server's identity, so the workflow refuses to connect to any other server |

With the [GitHub CLI](https://cli.github.com/), from inside the repository:

```sh
gh secret set DEPLOY_HOST --body "your_server"
gh secret set DEPLOY_USER --body "deploy"
gh secret set DEPLOY_SSH_KEY < ~/.ssh/githubscrapper_deploy
ssh admin@your_server 'cut -d" " -f1,2 /etc/ssh/ssh_host_ed25519_key.pub' | sed 's/^/your_server /' | gh secret set DEPLOY_KNOWN_HOSTS
```

Use exactly the same address in `DEPLOY_HOST` and `DEPLOY_KNOWN_HOSTS`, or the workflow will not recognise the server.

You can also add them on GitHub under **Settings > Secrets and variables > Actions**.

## 5. Deploy

Open the **Actions** tab, choose **Deploy to Linux Server** and select **Run workflow** on `main`.

Each deployment backs up `AppFiles` and `appsettings.json`, copies the new files, restarts the app and checks that the website responds. It never overwrites `appsettings.json` or `AppFiles`.

If you use a different domain, change the address in the workflow's **Check website** step.

## 6. Delete the local key

Once a deployment succeeds, GitHub has its own copy of the key, so delete yours:

```sh
rm ~/.ssh/githubscrapper_deploy ~/.ssh/githubscrapper_deploy.pub
```

GitHub never shows a saved secret again. If you need the key later, create a new one.

## Troubleshooting

| Problem | What to check |
|---|---|
| `Permission denied (publickey)` | The public key is in `/home/deploy/.ssh/authorized_keys`, and the folder and file permissions are `700` and `600` |
| `Host key verification failed` | The server was rebuilt or its address changed. Confirm it is really your server, then update `DEPLOY_KNOWN_HOSTS` |
| `sudo: a password is required` | The rule in `/etc/sudoers.d/deploy` matches the command in the workflow exactly |
| `rsync` reports `Permission denied` | The app's files belong to `deploy` |
| The **Check website** step fails | The app's log: `journalctl -u GithubScrapper -n 50` |

## Keeping it secure

- Never use `root` for deployments.
- Never commit a private key or paste it anywhere except GitHub secrets.
- To replace the key, repeat steps 2 to 6. Writing the new public key in step 3 removes the old one.
- Protect the `main` branch, since anyone who can push to it can deploy.

## References

- [Using secrets in GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
- [OpenSSH manual](https://man.openbsd.org/ssh)

<div align="center">
  <img src="https://raw.githubusercontent.com/Melduo/assets/main/cli/repl.png" alt="Melduo CLI" width="600" />
</div>

<h3 align="center">Ship to the cloud in minutes, not hours.</h3>

<p align="center">
  Melduo builds AI agents that handle deployment for you — provisioning,
  wiring, and shipping your code to your own cloud account — and stay on
  call to help you monitor and fix what comes up after, in plain language.
  Built for experts who want their infrastructure work done faster, and for
  builders without that background who need it done at all.
</p>

<p align="center">
  <a href="https://melduo.com"><b>melduo.com</b></a>
</p>

---

## Get started

```sh
npm install -g melduo
```

```sh
melduo login     # sign in with your Melduo account
cd your-project
melduo init      # one-time setup: detect your repo, pick an AWS profile + region
melduo deploy    # review the plan, then deploy
```

## What we're building toward

Deploying is one part of the loop. The goal is making the entire
lifecycle — deploying, monitoring, fixing, and eventually moving between
clouds without losing data or losing days — something any builder can do,
regardless of how deep their infrastructure knowledge goes. Today's release
is AWS and GitHub Actions; that scope grows from here.

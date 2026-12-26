# T3 Captains

Adds captains to the top of the T3 Code sidebar. A captain is a thread with a name, a role and a profile photo. You give it a job, and it starts and checks threads in your projects to get it done.

This is an unofficial change to [T3 Code](https://github.com/pingdotgg/t3code) 0.1.18. It is not made or supported by the T3 Code team.

## Install

You need the T3 Code **desktop app on 0.1.18**. Every machine it connects to should also be on 0.1.18.

1. Download `t3-captains.zip` from this repo's **Releases** page and unzip it somewhere permanent, such as your home folder.
2. In T3 Code, open **View → Use Custom Frontend…**.
3. Paste the full path to the unzipped `t3-captains` folder, for example `/Users/you/t3-captains`, and choose **Trust and Use**.

**Captains** now appears at the top of the sidebar. To go back to normal, choose **View → Restore Bundled Frontend**.

A custom frontend has full access to your T3 Code. Only install one from someone you trust. The complete change is in [`captains.patch`](captains.patch) if you want to read it first.

## Use

- **New captain:** click **+** next to Captains, then add a name, role, photo and job.
- **Turn a thread into a captain:** open the thread's menu and choose **Make captain…**.

Captains are told to run at most 4 threads at once, stop after 3 rounds of fixes, and ask before merging, deploying or deleting. These are instructions to the agent, not hard limits. Threads use your own agent accounts and their usage.

Photos are saved only on the computer where you add them.

## Updating T3 Code

This build is made for 0.1.18 and does not update itself. If something breaks after a T3 Code update, restore the bundled frontend.

## Build it yourself

You need the Node and pnpm versions listed in T3 Code's `package.json`.

```sh
git clone --depth 1 --branch v0.1.18 https://github.com/pingdotgg/t3code
cd t3code
git apply /path/to/captains.patch
pnpm install
cd apps/web && pnpm build
```

The result is in `apps/web/dist`.

## License

MIT, the same as T3 Code. See [LICENSE](LICENSE).

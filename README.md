<!---
{
  "id": "462165a5-597f-4f2d-9e2b-79d8f4de19da",
  "teaches": "Git: Fetch, Pull and Tracking Branches",
  "depends_on": ["e500eb07-846e-4250-aa0b-a2c9d2117af0", "2f4d1f4f-a53b-485e-a290-2da6b69353b2"],
  "author": "Stephan Bökelmann",
  "first_used": "2026-12-11",
  "keywords": ["git", "fetch", "pull", "push", "tracking branch", "upstream", "non-fast-forward"]
}
--->

# Git: Fetch, Pull and Tracking Branches

## 1) Introduction
As long as only one clone of a repository produces commits, `git push` and `git pull` just work. The interesting part begins when **two clones commit independently**. Then the histories diverge, a push is rejected, and you have to decide how the two lines of development come together again.

To handle this confidently, you need three concepts:

- **Remote-tracking branches** such as `origin/master`. They are your local, read-only memory of where a branch was on the remote *the last time you talked to it*. They do not update by themselves.
- **`git fetch`** downloads new commits from the remote and moves the remote-tracking branches. It never touches your own branches or your working directory.
- **`git pull`** is `git fetch` followed by an integration step (by default a merge) into your current branch.

A local branch can be configured to *track* a remote branch, its **upstream**. This is what allows you to type `git push` and `git pull` without any arguments, and what lets `git status` tell you that you are "ahead" or "behind".

In this exercise you simulate two developers with two clones of the same bare repository. The two clones may live on two different machines, or simply in two directories on the same machine.

### 1.1) Further Readings and Other Sources
- [Pro Git, Chapter 3.5: Remote Branches](https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches)
- [Git Documentation: git-fetch](https://git-scm.com/docs/git-fetch)
- [Git Documentation: git-pull](https://git-scm.com/docs/git-pull)

## 2) Tasks
1. **Set the Stage**: Create a bare repository on your remote machine as you did in [Git: Using Git over SSH on Your Own Remote-Machine](https://github.com/STEMgraph/650920e2-edbe-4dc5-8a0c-96e7d76344e3), push an initial commit containing a `README.md` to it, and then clone it **twice**:

   ```bash
   git clone <your-user>@<your-remote-host>:repos/sync-project alice
   git clone <your-user>@<your-remote-host>:repos/sync-project bob
   ```

   From now on, `alice` and `bob` are your two developers.

2. **Look at the Tracking Configuration**: In `alice`, run:

   ```bash
   git branch -vv
   git branch -r
   git status
   ```

   Find the place where Git tells you which remote branch your `master` is tracking.

3. **Alice Publishes a Commit**:

   ```bash
   cd alice
   echo "Alice was here" > alice.txt
   git add alice.txt
   git commit -m "Add alice.txt"
   git push
   ```

4. **Bob Commits Without Knowing**: Bob has not talked to the server since cloning.

   ```bash
   cd ../bob
   git status
   echo "Bob was here" > bob.txt
   git add bob.txt
   git commit -m "Add bob.txt"
   git push
   ```

   Notice that `git status` claimed Bob was "up to date" although this was no longer true. The push is rejected with `! [rejected] master -> master (fetch first)`.

5. **Fetch and Look Before You Merge**: In `bob`:

   ```bash
   git fetch
   git status
   git log --oneline --graph --all
   ```

   `git status` now reports that your branch and `origin/master` *have diverged*. Identify both commits in the graph.

6. **Integrate and Push**: Merge the fetched state into Bob's branch and publish the result:

   ```bash
   git merge origin/master
   git log --oneline --graph --all
   git push
   ```

7. **Do the Same with `git pull`**: Create one more commit in `alice` (do **not** fetch first) and one more in `bob`, each in a new file of its own, push Bob's commit, then run in `alice`:

   ```bash
   git pull
   ```

<details>
  <summary>Git asks how to reconcile divergent branches</summary>
  Recent versions of Git refuse to guess whether you want to merge or rebase when the branches have diverged. For this exercise choose the merge behaviour, either once with <code>git pull --no-rebase</code> or permanently with <code>git config --global pull.rebase false</code>.
</details>

   Afterwards push from `alice` and pull in `bob` until `git log --oneline --graph --all` looks identical in both clones.

8. **Publish a New Branch**: In `alice`, create a branch and try to push it:

   ```bash
   git switch -c feature
   echo "A new feature" > feature.txt
   git add feature.txt
   git commit -m "Start feature"
   git push
   ```

   Git stops with `The current branch feature has no upstream branch`. Set the upstream while pushing:

   ```bash
   git push -u origin feature
   git branch -vv
   ```

9. **Pick Up the Branch on the Other Side**: In `bob`:

   ```bash
   git fetch
   git branch -r
   git switch feature
   git branch -vv
   ```

   Git creates a local `feature` branch that tracks `origin/feature` automatically.

10. **Tags Travel Separately (Optional)**: If you have completed [Git: Working with Tags](https://github.com/STEMgraph/35eb6085-0a91-4740-a611-b7f7077e91fc), create an annotated tag in `alice`, run `git push`, and check with `git ls-remote --tags origin` whether it arrived. Then run `git push --tags` and check again.

## 3) Questions
1. What is the difference between `master`, `origin/master` and the branch `master` on the server?
2. Why did `git status` in Task 4 report that Bob was up to date?
3. Which of `git fetch` and `git pull` can change the files in your working directory?
4. What does "non-fast-forward" mean, and why does Git reject such a push instead of just accepting it?
5. What exactly does the option `-u` in `git push -u origin feature` store, and where can you see it afterwards?
6. Why is `git fetch` followed by a look at `git log --graph --all` often a better habit than a blind `git pull`?
7. What would have happened in Task 6 if Alice and Bob had edited the same line of the same file?

## 4) Advice
Make `git fetch` a reflex. It is always safe, it never changes your work, and it turns `git status` into an honest report. Only after you have seen what the other side did should you decide whether to merge.

Resist the temptation to "solve" a rejected push with `git push --force`. It would silently delete the other developer's commits from the server.

Everything you did here used a single remote called `origin`. Nothing stops you from having several. That is the topic of [Git: Working with Multiple Remotes](https://github.com/STEMgraph/78f6fae8-ab1d-49ec-b0c9-733289c6bce0).

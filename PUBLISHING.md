# Publishing this essay on GitHub

This repository contains a written essay, not a software product. The simplest publication method is to create a public GitHub repository and commit the Markdown files. GitHub renders Markdown directly, and the root `README.md` appears on the repository's front page.

## Recommended first publication

1. Sign in to GitHub and create a new repository.
2. Use a clear name such as `ai-collaboration-common-ground`.
3. Set visibility to **Public** if you want anyone to read it.
4. If you plan to push this prepared folder from your computer, create the repository without initializing another README. (Alternatively, initialize it with a README and clone that repository before copying these files into it.)
5. Copy the contents of this folder into the repository.
6. Commit the files with a message such as `Publish bilingual essay` and push the commit to GitHub.
7. Open the repository page and check that the README links work and both language editions render correctly.

You can do this with GitHub Desktop or Git from the command line. A basic command-line flow, after creating an empty repository on GitHub, is:

```bash
git init
git branch -M main
git add .
git commit -m "Publish bilingual essay"
git remote add origin https://github.com/YOUR-USERNAME/ai-collaboration-common-ground.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. If you created the repository with a README already, clone it first and copy these files into the cloned folder rather than running `git init` again.

## Do you need GitHub Pages?

Not at first. A public repository already gives you readable Markdown pages and a front page with the README. This is enough to publish and share the essay.

Use **GitHub Pages** only if you want a more traditional reading website, such as a custom article layout, navigation between essays, a custom domain, or a blog-like presentation. Pages publishes a static website from files in a repository. It can publish from a selected branch and folder, or through a GitHub Actions workflow.

For this one-essay project, start with the Markdown repository. Add Pages later only if the reading experience or presentation needs it.

## What this essay repository does not need

Unless the project grows into something else, you do not need:

- application code, package managers, dependencies, or build scripts;
- automated tests or continuous integration;
- software release packages, binaries, or versioned product releases;
- issue templates, pull-request templates, or a contribution process;
- a complex documentation website.

A clear README, well-organized language files, reliable references, and a visible revision history are enough.

## Editing and updating the essay

Make corrections directly in the relevant language file, then commit the change. Git records the revision history, so readers and collaborators can see how the text evolved. If the English edition changes, check that it still matches the argument and qualifications in the Chinese source.

## Sources

- [GitHub Docs: Creating a repository](https://docs.github.com/en/get-started/start-your-journey/creating-a-repository-for-your-project-on-github)
- [GitHub Docs: About README files](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
- [GitHub Docs: GitHub Pages quickstart](https://docs.github.com/en/pages/quickstart)
- [GitHub Docs: About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
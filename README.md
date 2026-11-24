# Hello!

Welcome to the Github repo that stores all files that give form to the MAGIC website!

This site uses a combination of HTML, JavaScript and CSS languages. It is intentionally structure to be easy to edit and update.



## Content directories (Easy edits!)

- `/_content/` 

## Structure directories (Change at your own risk!)




## Preview the site locally

This site is built with [Jekyll](https://jekyllrb.com/) (via the [`github-pages`](https://pages.github.com/) gem). A local preview lets you check edits in the browser before they go live.

You need **Ruby 3.3** and **Bundler**. Install steps differ by operating system; the preview command at the end is the same everywhere.

### Mac

1. Install [Homebrew](https://brew.sh/) if you do not already have it.
2. Install Ruby 3.3:

```bash
brew install ruby@3.3
```

3. Put Ruby 3.3 on your `PATH` (Homebrew usually prints the exact lines; for zsh they often go in `~/.zprofile`).
4. Install Bundler:

```bash
gem install bundler
```

5. Check that both are available:

```bash
ruby --version   # should show 3.3.x
bundle --version
```

### Windows

1. Install Ruby 3.3 with the [RubyInstaller for Windows](https://rubyinstaller.org/) (choose a 3.3.x build with DevKit / MSYS2 when prompted).
2. Open a new **Command Prompt** or **PowerShell** window after install.
3. Install Bundler:

```bash
gem install bundler
```

4. Check that both are available:

```bash
ruby --version   # should show 3.3.x
bundle --version
```

### Linux

1. Install Ruby 3.3 with your package manager, or use a version manager such as [rbenv](https://github.com/rbenv/rbenv) or [asdf](https://asdf-vm.com/). Exact package names vary by distribution.
2. Install Bundler:

```bash
gem install bundler
```

3. Check that both are available:

```bash
ruby --version   # should show 3.3.x
bundle --version
```

### Start the local preview (all platforms)

In a terminal, go to the folder where this repository lives on your computer.

The first time (or after gem dependencies change), install project gems:

```bash
bundle install
```

Then start the preview server:

```bash
bundle exec jekyll serve
```

Open [http://localhost:4000](http://localhost:4000) in your browser. Jekyll rebuilds when you save files (including markdown under `_content/`); refresh the page to see changes.

To stop the server, press **Ctrl + C** in the terminal.

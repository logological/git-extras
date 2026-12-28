git-add-timestamp(1) -- Commit files using their modification timestamps
========================================================================

## SYNOPSIS

`git add-timestamp` [--timestamp=(both|author|committer)] [<options>] [--] <path>...

## DESCRIPTION

Adds and commits files one at a time, dating each commit to the file's modification timestamp. This helps to migrate projects kept under manual version control (for example, as periodic backups of a project directory) into a Git repository.

Each new or changed file gets its own commit with the message "Import &lt;file&gt;". Unchanged files are skipped. Deletions are not recorded.

Directories are processed recursively, including hidden files. Files and directories named `.git` are skipped. Symbolic links are committed as links, using the timestamp of the link itself. Paths are taken literally, so Git pathspec wildcards and magic are not interpreted.

Commits are created in the order in which files are processed, which is not necessarily chronological order. To commit all files in chronological order, something like the following can be used (assuming GNU findutils and GNU coreutils):

  find . -name .git -prune -o \( -type f -o -type l \) -printf '%T@\t%P\0' |
      sort -zn | cut -zf2- | xargs -0 -r git add-timestamp --

## OPTIONS

Options must precede the first path.

  --timestamp=(both|author|committer)

    Choose which commit dates are set to the modification timestamp: `author` sets only the author date (as with `GIT_AUTHOR_DATE` or `git commit --date`), `committer` sets only `GIT_COMMITTER_DATE`, and `both` sets both.  The default is `both`.

  --ignore-errors

    Continue after a failure instead of exiting immediately. (This option is also passed to `git add`.)

  &lt;options&gt;

    All other options are simply passed to `git add`. The exceptions are `--pathspec-from-file` and `--pathspec-file-nul`, which are not supported.

Some `git add` options may not work as expected. Each commit takes the file from the working tree, so selections made with `--patch` are not preserved, and `--chmod` changes may be lost. Ignored files cause an error unless `--force` is given. Do not rely on `--dry-run` to prevent commits, as changes which are already staged may still be committed.

## EXAMPLES

Import all files in the current directory and its subdirectories

    $ git add-timestamp .

Import two files

    $ git add-timestamp README src/main.c

Set only the author date to the modification timestamp

    $ git add-timestamp --timestamp=author .

Include ignored files, and continue after any failures

    $ git add-timestamp --force --ignore-errors .

## EXIT STATUS

Returns 0 on success, and 1 on a usage error, an unsupported option, or a failure to process a file or directory.

## AUTHOR

Written by Tristan Miller &lt;<tristan@logological.org>&gt;

## REPORTING BUGS

&lt;<https://github.com/tj/git-extras/issues>&gt;

## SEE ALSO

&lt;<https://github.com/tj/git-extras>&gt;

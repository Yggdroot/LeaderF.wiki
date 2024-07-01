## About
`Leaderf git` is a plugin focused on offering a smooth, intuitive, and efficient Git experience within Vim. It helps developers enhance their productivity and streamline their workflow.

## Requirements

* `git` command is available.
* Vim or Neovim supports Python.

## Why

* Ease Of Use

  `Leaderf git` stands out for its simplicity and ease of use. Its straightforward commands allow developers to perform Git operations directly within Vim without needing extensive learning or setup. This makes it accessible even to those who are new to Git or Vim.

* Efficient Navigation

  `Leaderf git` utilizes advanced search functionalities, including fuzzy search, to rapidly locate specific commits, files, and changes within the repository. This accelerates navigation through codebases, reducing the time spent searching for relevant information.

* Intuitive Diff View

  `Leaderf git` offers multiple viewing options for diffs, such as side-by-side comparisons and unified views. These features allow developers to quickly assess and understand code changes without delays, enhancing productivity during code reviews and troubleshooting.

* High Performance

  `Leaderf git` is optimized for performance, handling large repositories with ease. Its asynchronous command execution and optimized algorithms ensure Git operations are executed swiftly and responsively.

## Features
### Leaderf git diff

```help
usage: Leaderf[!] git diff [-h] [--cached] [--directly | --explorer] [--position <POSITION>]
                           [--navigation-position <POSITION>] [-s | -u] [--current-file]
                           [extra ...]
options:
  -h, --help            show this help message and exit
specific arguments:
  --cached, --staged    run 'git diff --cached'
  --directly            output the diffs directly
  --explorer            view changed files in a tree explorer
  --position <POSITION>
                        specifies the position of the diffs window
  --navigation-position <POSITION>
                        specifies the position of the navigation panel
  -s, --side-by-side    show diffs in a side-by-side view
  -u, --unified         show diffs in a unified view
  --current-file        show diffs of current file
  extra                 extra arguments of git diff
```

* :Leaderf git diff


https://github.com/Yggdroot/LeaderF/assets/2705841/4917699b-b252-457a-aa23-047e119565ab

You can fuzzy find a file to view the diffs. Use `:Leaderf git diff --recall` to resume the fuzzy search.  
In the diff file, `]c` is used to jump to the next change, `[c` is used to jump to the previous change, `<CR>` is used to jump to the corresponding file to edit it.  
To customize the shortcut keys, for example,
```vim
let g:Lf_GitKeyMap = {
            \ 'previous_change': '<C-N>',
            \ 'next_change': '<C-P>',
            \ 'edit_file': 'e',
            \ }
```

* :Leaderf git diff --side-by-side

https://github.com/Yggdroot/LeaderF/assets/2705841/ddac58ce-036d-4949-9cf6-95d437e04818

In the diff file, `]c` is used to jump to the next change, `[c` is used to jump to the previous change, `<CR>` is used to jump to the corresponding file to edit it.  
To customize the shortcut keys, for example,
```vim
let g:Lf_GitKeyMap = {
            \ 'previous_change': '<C-N>',
            \ 'next_change': '<C-P>',
            \ 'edit_file': 'e',
            \ }
```

* :Leaderf git diff --explorer

https://github.com/Yggdroot/LeaderF/assets/2705841/a842e84c-9d4e-49bb-8c5f-121934329d37

![image](https://github.com/Yggdroot/LeaderF/assets/2705841/be67751c-5bc9-4280-8382-26a51b994bb8)

https://github.com/Yggdroot/LeaderF/assets/2705841/f9b94bc3-9601-410a-87b7-560a83dd5658




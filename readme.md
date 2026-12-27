
(This is just bare minimum and bad documentation of what this program is doing that I've thrown together real quick.)

# UdonGitFilters

This program reduces the amount of merge conflicts caused by Udon and UdonSharp. It works on the assumption that the `SerializedUdonPrograms` folder (`[Aa]ssets/[Ss]erialized[Uu]don[Pp]rograms`) is in `.gitignore`, which it should be because that contains purely generated files. The filters applied to scene, prefab and asset files then unset references to these generated files (such that they are not stored in git, but them existing in a local file does not cause the file to be considered modified).

For udon sharp asset files they get completely replaced with clean/empty/new udon sharp asset files inside of git, since the content of these files is also purely generated aside from the name and cs file reference, and they must be included in git for their meta file to keep references to them intact.

For udon graph asset, scene and prefab files the references to serialized udon program asset files get unset.

## Compression

When the `--use-compression` argument is set, files >=10 mebibytes get compressed by running them through `7z` (seven zip) using the `xz` compression format.

**Important:** Only use compression if really necessary. Compression is not deterministic across platforms nor implementations of the same compression format. This can and will lead to situations where checking out a file makes it immediately show up as modified again, simply because it compressed differently on the local machine using the currently installed version of `7z`. Especially noticeable when collaborating with other people (which is kind of what git is good at and used for).

This is also the reason why it is hard coded to only compress files >=10 mebibytes, so it can be enabled for scene files and prefab files and it will only actually compress the files that need it. The vast majority of prefabs are smaller than 10 MiB, same for test or demo scenes. Therefore this would mainly compresses the main and big scene files.

Though truthfully even then I would recommend only enabling compression if prefab or scene files are reaching hundreds of MiB, and you would like to reduce the amount of storage these files are taking up on github/gitlab to reduce costs.

## Seven Zip

In order to use compression seven zip must be installed and the `7z` executable must be in a folder that is included in the PATH environment variable. The `xz` compression format, which uses `LZMA2` compression method, must be supported.

## Git LFS Limitation

To be clear, this program can be used together with git lfs, the configuration for which is shown in [Usage](#usage).

The downside to having a file running through both the udon git filters as well as git lfs is that I have currently not implemented a wrapper around git lfs's git filter process, which subsequently means git will start a new process for each filtered file one by one after one another, sequentially, which is quite notably slower than the git filter process feature.

If one is familiar with git lfs, one might be aware of git lfs providing its own filter extensions feature. One might think that the udon git filters should be put in there rather than piping the output of each filter into the next. Unfortunately however git lfs's implementation of their filter extensions requires `clean` and `smudge` round trips to result in perfectly identical output.

In my (not so humble) opinion, this requirement makes git lfs's filter extension feature rather useless. The kinds of filters I can think of do not have identical output in `clean` `smudge` round trips. Neither do the udon git filters - and it's impossible for them to - therefore the git lfs filter extension feature cannot be used.

## Dotnet

The dotnet 8.0 sdk and runtime must be installed. Run `dotnet sdk check` to see what is installed.

## Usage

```shell
git clone https://github.com/JanSharp/UdonGitFilters.git
cd UdonGitFilters
dotnet restore
dotnet publish
```

Copy the path of the executable and use that full path in the git config file or put the folder path into the PATH environment variable and just use `UdonGitFilters` in the git config file.

On Linux you can also just create a symlink in `/usr/local/bin` to the `UdonGitFilters` executable, for example: `sudo ln -s /mnt/big/dev/UdonGitFilters/bin/Release/net8.0/UdonGitFilters /usr/local/bin/UdonGitFilters`

Example full executable path to use when PATH was not set: `/mnt/big/dev/UdonGitFilters/bin/Release/net8.0/UdonGitFilters`\
Example folder path to put into PATH: `/mnt/big/dev/UdonGitFilters/bin/Release/net8.0`\
Example executable name to use if PATH was set: `UdonGitFilters`

Run `git config --global --edit` (I hope you've got a usable text editor defined for git)

The following are supported by this program:

```
[filter "udon-git-filters"]
  clean = UdonGitFilters clean -- %f
  smudge = UdonGitFilters smudge -- %f
  process = UdonGitFilters filter-process
  required = true
[filter "udon-git-filters-with-compression"]
  clean = UdonGitFilters clean --use-compression -- %f
  smudge = UdonGitFilters smudge --use-compression -- %f
  process = UdonGitFilters filter-process --use-compression
  required = true
[filter "udon-git-filters-and-lfs"]
  clean = UdonGitFilters clean -- %f | git-lfs clean -- %f
  smudge = git-lfs smudge -- %f | UdonGitFilters smudge -- %f
  required = true
[filter "udon-git-filters-with-compression-and-lfs"]
  clean = UdonGitFilters clean --use-compression -- %f | git-lfs clean -- %f
  smudge = git-lfs smudge -- %f | UdonGitFilters smudge --use-compression -- %f
  required = true
```

And then in `.gitattributes` for example:

When not using git lfs:
```
# Filters from https://github.com/JanSharp/UdonGitFilters
*.unity filter=udon-git-filters merge=unityyamlmerge -text
*.prefab filter=udon-git-filters merge=unityyamlmerge -text
*.asset filter=udon-git-filters merge=unityyamlmerge -text
```

When using git lfs:
```
# Filters from https://github.com/JanSharp/UdonGitFilters
*.unity filter=udon-git-filters-and-lfs diff=lfs merge=lfs -text
*.prefab filter=udon-git-filters-and-lfs diff=lfs merge=lfs -text
*.asset filter=udon-git-filters merge=unityyamlmerge -text
```

And then any other `.asset` files that need to be in git lfs should be defined after these lines in order for those to override this filter. I think that's how that works, I've not actually confirmed it 100%.

And since I've mentioned `unityyamlmerge` here, look at this if you'd like: https://docs.unity3d.com/Manual/SmartMerge.html

Though I'll be honest, whenever I've personally had to merge scene or prefab files using this tool, while it resolves the merge conflicts, the resulting scenes or prefabs have hardly been usable for me. It might work for some very minor merges, but any substantial ones and it'll likely either break the prefab by having "2 root objects", or make it so hard to understand what exactly needs manual attention that it's easier to just redo the changes that were attempted to be merged manually.

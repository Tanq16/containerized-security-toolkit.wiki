The following is a non-exhaustive list of tools installed on the security docker image, grouped by their categories. Expand on each to get the list in that section.

### General Security-Focussed Tools

* GDB with PWNdbg and Binwalk
* Nmap and Ncat
* GoBuster & Nikto
* Hydra and John The Ripper
* Selective SecLists wordlists at `/opt/lists`
* MetaSploit and SearchSploit (ExploitDB)
* SemGrep
* ProjectDiscovery Tools &rarr; 
    * subfinder
    * naabu
    * httpx
    * dnsx
    * mapcidr
    * proxify
    * nuclei
    * cloudlist
    * uncover
* Hakrawler (by HakLuke)
* Hakrevdns (by HakLuke)
* Haktldextract (by HakLuke)
* Assetfinder (by Tomnomnom)
* HTTProbe (by Tomnomnom)
* GAU - get all urls
* DalFox
* Insider
* Amass
* SMAP
* Metabigor
* TestSSL
* SQLMap

### Cloud Security Tools

* AWS, Azure and GCloud CLI
* Terraform
* KubeAudit
* Trivy
* ScoutSuite
* KubeCTL
* CloudSploit

### Development Oriented Tools

* PHP
* Python and iPython
* Golang
* NodeJS, NPM and YarnPKG
* Ruby
* Perl
* NginX
* GCC
* Make

### QoL Tools

* ZSH shell with Oh-My-Zsh, auto-completion, FZF, LSD, RipGrep, Ugrep, Fd-Find and the SpaceShip Prompt
* VIM with SpaceVim and Nord theme
* TMUX with Nord theme, custom config file with mouse support plugins and custom shortcuts + tmux_sensible plugin
* Custom aliases within `.zshrc`
* JSON Tools &rarr; JQ, JC and Gron
* Python Rich library and Rich-CLI tool
* OpenSSL, OpenSSH, Tree, Git, WGET, Curl and some INET tools
* Shell functions for file encryption/decryption - `fencrypt` and `fdecrypt` to encrypt using AES 256 ECB mode on a file

`Note` &rarr; The minimal image is available with the tags `minimal` and `minimal_apple`. It basically contains a minimal subset of tools from the full image (6.9 GB), and is therefore smaller in size (2.06 GB).

# Hazel rules folder

Hazel writes its rule exports (`*.hazelrules`) into this folder, because the
`hazel` role points Hazel's sync folder here (`NSNavLastRootDirectory`).

The exports are gitignored on purpose. They embed personal folder paths and
rule names, so they must not land in this public repo. This README keeps the
folder in git so it exists on a fresh checkout.

Restore on a new Mac:

1. Run the `hazel` role (`ansible-playbook dotfiles.yml --tags hazel`).
2. Copy your `*.hazelrules` files from your private backup into this folder.
3. Hazel picks them up from the sync folder.

Back up the rules somewhere private (for example a private repo or your
encrypted backup). They are not recoverable from this repo.

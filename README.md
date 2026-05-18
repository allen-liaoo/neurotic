# Neurotic Nix
An absolutely minimal way to implement the Dendritic pattern or similar, without large external dependencies like flake-parts.

Import agnostic - doesn't care if you use recursve imports or manual imports. If you want a more dendritic-like experience, use recursve imports.

The main idea is to define a top-level module with an option declaration containing attributes of `deferedModules`. This allow one to write top-level modules containing different types of configs (NixOS, Home-Manager, Darwin, etc.) and grab the merged version of the configs to be evaluated (i.e. calling `lib.nixosSystem`) and outputted.

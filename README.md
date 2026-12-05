# Oganesson  
A custom CLI built to replace my earlier bash wrapper, cshift-cli.  

This project is a work in progress, more info will come soon.  


## My progress!  

- Have a handler for commands not built-in  
- Have an init system for running commands on startup and checking the aliases file and history (not fully functional)  
- Have a function to add to the history file  
- Have a function to run the previous command again (It works now!)  
- Have a function to clear the screen  
- Have a function to change directories  

It's actually functional now, but it basically functions as a wrapper to sh like the old project, this is temporary.  

## Releases
I added a universal MacOS binary, will be available in the releases page.  
Soon there will be Linux binaries for aarch64 and x86_64  

These binaries will be up to date as I make progress  

## Some dependencies I added for now and may try to remove later  
This project uses Boost, nlohmann/json, and arun11299/cpp-subprocess. You can find Boost [here](https://github.com/boostorg/boost)), nlhomann/json [here](https://github.com/nlohmann/json), and arun11299/cpp-subprocess [here](https://github.com/arun11299/cpp-subprocess)

### For copyright statements, see COPYRIGHTS.md.

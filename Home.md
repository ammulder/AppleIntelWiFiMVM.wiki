# AppleIntelWiFiMVM

For the overview and installation instructions, see the main project page at https://github.com/ammulder/AppleIntelWiFiMVM/

## Development Blog

Should be going live soon.  Check back for a URL.

## Development Notes

My current work is directed toward being able to fully initialize a network card.  That is to say, put it into a state where it could be operated, if there was anything there to give it commands.  After that, we'll look at things like telling it to scan for available networks, or telling it to connect to a network.

Here are a couple pages with notes on TODO's and progress.  Right now this all applies to the "Porting" branch.
* Specific [[Linux functions that need to be replaced|Linux API Calls]]
* The huge [[list of things that has to happen to start the driver|iwlwifi Startup]]
* The [[startup process for the new driver|AppleIntelWiFiMVM Startup]]
# About

We use a forked version of MapBox's Maki project to build and maintain icons for our maps.

# Setup

## Install Inkscape

1. Download the latest release from [inkscape.org](http://inkscape.org))
2. Move the DMG over to your applications directory
3. Launch Inkscape to test installation
4. If you see a "Where is X11?" dialog, you will need to link to "Applications/Utilities/XQuartz"
5. Add an alias to the Inkscape command line tools to <code>~./bash-profile</code>: <code>export PATH="/Applications/Inkscape.app/Contents/Resources/bin:$PATH"</code>
6. If you have Terminal open, restart it
7. To test the Inkscape command line tool, type <code>which inkscape</code> into a Terminal session

## Install other dependencies

1. Install Homebrew, if it isn't already installed
2. Install ImageMagick: <code>brew install imagemagick</code>
3. Install GhostScript: <code>brew install ghostscript</code>

## Clone NPS Maki Repository

- Clone the repository from GitHub: <code>git clone https://github.com/nationalparkservice/maki.git</code>

## Test the Build

- CD into the new directory: <code>cd maki</code>
- Run render.sh: <code>sh render.sh</code> to test the build process
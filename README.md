# How to build the website

Requirements:
- [npm](https://nodejs.org/en/download) and know how to use it

Before you can build the website, you need to install all dependencies, you can do it with `npm i` on the terminal. Also, you need to remove the last two options in `astro.config.mjs`. Now, you can finally build it with `npm run build`, the files are in `/dist`

# How to add a new song
In the file `Album.astro`, which is inside of `/src/components/`, you will find a constant named `songs`. 
Then, you add the name of the song inside `names` and the link inside `links`. You should rebuild the website to apply changes.
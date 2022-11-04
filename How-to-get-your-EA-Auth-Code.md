This is a guide on how to generate an auth code to login to EA.

First, open [this magic link](https://accounts.ea.com/connect/auth?client_id=JUNO_PC_CLIENT&response_type=code&nonce=1&pc_sign=eyJhdiI6InYxIiwiYnNuIjoiRzJDN002MyIsImdpZCI6Mzk4NzYsImhzbiI6IkFSUkFZMCIsIm1hYyI6IiQwMGZmOWJiNGMyYTAiLCJtaWQiOiI3NTc3MTg0MDY1MDM5NjIzNTkxIiwibXNuIjoiLkcyQzdNNjMuQ05DTUswMDA5NDAwMjYuIiwic3YiOiJ2MSIsInRzIjoiMjAyMi0yLTI3IDEzOjM1OjQyOjI0NiJ9.XPSVI2ksrbveN_FcG2ep_1QpqLphs-cWZRgcsSnIfsI). One of two things will happen:

### If you see an EA sign in screen:

- Press `F12` (or `Ctrl+Shift+I`/`⌥⌘I`) to open the devtools, and head to the `Console` tab on the top right
- Log into EA as you usually would
- Once you log in, the whole page should turn blue, and in the console a new log should appear:

![image](https://user-images.githubusercontent.com/20621396/199928193-f0a2364b-fa8a-4c32-9f66-95d2c182575d.png)

### If the page doesn't seem to load:

This means you are already logged in on that browser.

- Press `F12` (or `Ctrl+Shift+I`/`⌥⌘I`) to open the devtools, and head to the `Network` tab on the top right
- On chrome, due to a bug, the URL dissapears when opening devtools. So, with the `Network` tab open, copy the link above and open it in that tab
- You should see a new red request appear. Right click on it and copy the link:

![image](https://user-images.githubusercontent.com/20621396/200052713-aa428209-ec5a-4bae-8df9-0382ad045a13.png)

### The link

Either way, you should end up with a link that looks like `qrc:/html/login_successful.html?code=...`. Paste that link into the plugin's settings page, and you should be good to go!


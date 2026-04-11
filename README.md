# 2026 #HouseOfCode Landing Page - Light Teachings

This is the landing page for #HouseOfCode 2026's Virtual Demo Page

## Installation

This is set up through use with Docker, however can also be accessed statically for quick access

### Docker (Recommended)

1. Clone down the repository
   `git clone https://github.com/pkncoder/HouseOfCode2026-LandingPage.git`

2. Change your current directory:
   `cd HouseOfCode2026-LandingPage`

3. Let Docker set up the container:
   `docker compose up --build`

4. Connect to the new web server on **Port 80** (compose.yaml) through your browser
   `http://127.0.0.1:80`

### Static Site Access

You have to open index.html through your browser, and the link will change from computer to computer/user to user.

Some file browsers may be able to open the file naively into your browser.

For some examples with the cloned directory in the '~' directory:

1. MacOS
   `file:///Users/{user}/HouseOfCode2026-LandingPage/nginx/web/index.html`

2. Linux
   `file:///home/{user}/HouseOfCode2026-LandingPage/nginx/web/index.html`

3. Windows
   `file:///Users/{user}/HouseOfCode2026-LandingPage/nginx/web/index.html`

Replace {user} with your computer's username that is logged in.

## License

This project is licensed under the [MIT](LICENSE) License.

# Garage Android app

This is a thin Android shell around your Garage website. It opens your GitHub Pages site and adds
the phone parts a browser can't do: watching for driving with the screen off, and a notification
asking which vehicle you are driving. Website updates show up in the app without rebuilding it.

1. Edit `site-url.txt`: replace the text with your GitHub Pages address (for example https://yourname.github.io/garage/).
2. Upload everything in this folder to a new GitHub repository, with `package.json` and `site-url.txt` at the top level.
3. Open the repository's Actions tab, choose "Build APK", click Run workflow, wait for the green tick.
4. Open the finished run, download `garage-apk`, unzip it and install `app-debug.apk` on your phone.
5. In the app: Mileage log, switch on "Watch for driving". Allow location "all the time" and notifications.
   Then in phone Settings > Apps > Garage > Battery choose Unrestricted.

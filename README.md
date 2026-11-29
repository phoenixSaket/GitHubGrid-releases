# GitHub Grid

A macOS desktop widget that shows a GitHub user's contribution graph.

## Features

- Reads the public contributions page (`github.com/users/<username>/contributions`)
- No token or sign-in required
- Private contributions appear only if the user turned on "Include private contributions on my profile"
- Four sizes: small (recent weeks and total), medium (grid with month labels), large and extra large (full year with total, current streak, longest streak, best day, and a legend)
- Refreshes every 30 minutes, retries after 10 minutes on failure
- Keeps showing the last good data when offline
- Follows light and dark mode and the tinted widget style
- Right-click the widget to change the username, click it to open the GitHub profile

## Install

- Requires macOS 14 or later
- Download `GitHubGrid-<version>-macOS.dmg` (or `.zip`) from [Releases](https://github.com/phoenixSaket/GitHubGrid-releases/releases/latest)
- Drag GitHub Grid to Applications
- It is not notarized: the first time, open it, then go to System Settings > Privacy & Security and click "Open Anyway"
- Open the app once so macOS registers the widget
- Right-click the desktop > Edit Widgets > search GitHub

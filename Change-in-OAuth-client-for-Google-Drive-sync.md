## Problem

We need an OAuth client for Google Drive sync. This client doesn't have any access on its own (credentials are stored in your browser), but it has to be attached to a project for API traffic billing purposes. So far this client was hosted in a Google project in the "google.com" org (I used to work at Google and I created this project a long time ago before the concept of orgs even existed). I've already left Google, and with me not being there, old project may get closed at any time.

## Solution

I've already created a new project and a new OAuth client, however, to make a switch to the new client you'll have to clear the existing setup ("Stop Syncing" in options), and set it up again ("Setup Sync" in options).
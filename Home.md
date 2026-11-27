# IP2Location for Matomo

IP2Location for Matomo adds IP2Location geolocation lookup to your Matomo visitor log. It works with a local IP2Location BIN database or with the IP2Location.io web service, and it can download and refresh the BIN file on its own.

Requires Matomo 5.x.

## What you get

Depending on the database edition, Matomo can report the visitor's country, region, city, latitude and longitude, ZIP or postal code, time zone, ISP, domain, connection type, mobile carrier, usage type and ASN. LITE editions cover a subset of these fields; commercial editions add the rest.

It runs in two setups:

- Matomo installed on its own, with plugin files in `plugins/` and the database in `misc/`.
- Matomo for WordPress, where the plugin is a WordPress plugin and keeps its database in `wp-content/uploads/matomo/`.

## Requirements

- Matomo 5.x (standalone) or the Matomo Analytics plugin for WordPress 4.x and later.
- PHP 7.2.5 or later.
- An IP2Location BIN database, or an IP2Location.io API key.
- Write access to the Matomo data directory if you want automatic database downloads.

Download the database from https://lite.ip2location.com (free) or https://www.ip2location.com (commercial). To use the web service instead, sign up at https://www.ip2location.io.

## Installation

### Matomo (standalone)

1. Log in to Matomo as a superuser.
2. Go to **System → Plugins → Install new plugins** (Marketplace).
3. Search for **IP2Location**, then install and activate it.
4. Continue with the configuration steps below.

### Matomo for WordPress

1. Install and activate the **Matomo Analytics** plugin first.
2. In WordPress, go to **Plugins → Add New → Upload Plugin**, upload the IP2Location archive and activate it, or copy the plugin folder to `wp-content/plugins/IP2Location` and activate it under **Plugins**.
3. The plugin registers itself with Matomo. You should see **IP2Location (Matomo Plugin)** in the WordPress plugin list.

The folder must be named `IP2Location`. Matomo takes the plugin name from the directory name, so the plugin will not load under any other name.

## Configuration

Open the settings page:

- Standalone: **System → IP2Location**.
- Matomo for WordPress: open `https://YOUR-SITE/wp-content/plugins/matomo/app/index.php?module=IP2Location&action=config` while logged in as a WordPress administrator. Third-party plugin pages do not appear in the WordPress menu.

### Lookup mode

**IP2Location BIN Database** looks up the visitor's IP in a local file. The plugin makes no network call per visit, so this is the fastest mode.

**IP2Location.io Geolocation API Service** sends each lookup to IP2Location.io. Enter your API key and save.

The free IP2Location.io plan covers 50,000 queries a month.

### BIN database settings

With BIN mode selected, the page shows:

| Setting | What it does |
| --- | --- |
| **Database Code** | Package to use, for example `DB1BIN`, `DB3LITEBIN` or `DB3BIN`. |
| **Include IPv6** | Tick to download the IPv6 edition, which answers both IPv4 and IPv6 queries. |
| **Database Path** | Directory that holds the BIN file. Leave it empty for the default: `misc` in a standalone install, `wp-content/uploads/matomo/misc` under WordPress. |
| **Download Token** | Token from the IP2Location download section. Saving the form checks the token, downloads the archive and installs the BIN file. |

Once a database is installed, the page shows the file name, database date and file size, so you can confirm the plugin found it.

### Automatic database updates

Once a download token is saved, the **Scheduled Task** section offers **Off** and **Monthly**. The monthly option asks the IP2Location server whether a newer build exists and replaces the BIN file when there is one. The last run time appears next to the option.

The task runs through Matomo's scheduler, which needs a configured Matomo cron job or, under WordPress, a working WP-Cron.

To run the update by hand:

```
./console core:run-scheduled-tasks --force "Piwik\Plugins\IP2Location\Tasks.downloadBinDatabase"
```

WordPress has no console command. Trigger scheduled tasks from the Matomo system report page or with WP-CLI instead.

### Selecting the provider

Standalone: go to **System → Geolocation**, select **IP2Location** and save.

Matomo for WordPress: open `https://YOUR-SITE/wp-content/plugins/matomo/app/index.php?module=UserCountry&action=adminIndex` and select **IP2Location**.

Matomo for WordPress runs its own monthly GeoIP database update, and that update switches the active provider back to the built-in GeoIP2. If location data stops coming from IP2Location, re-select the provider.

## Uploading the BIN file manually

You can skip the download feature and copy the BIN file yourself.

Standalone installations expect the file in `misc` under the Matomo root. For the default `/var/www/html` installation that is `/var/www/html/misc`.

Matomo for WordPress expects `wp-content/uploads/matomo/misc`. Upload the file there with your host's file manager, or set **Database Path** to any absolute path the web server can read.

Use the IPv4 BIN file for IPv4-only lookups. Use the IPv6 BIN file if you need both IPv4 and IPv6; it answers both.

## Troubleshooting

**The database is not detected.** Check that the file is in the expected directory and that the web server user can read it. Point **Database Path** at the folder explicitly. File names must follow the IP2Location convention, for example `IP2LOCATION-LITE-DB1.BIN`.

**The download says invalid token.** The plugin checks the token with IP2Location before downloading. Copy the token again from the download section of your IP2Location account and remove any extra spaces.

**Visits show no location.** Confirm **System → Geolocation** has IP2Location selected and that the lookup mode is configured. In BIN mode, a missing or unreadable BIN file leaves the provider unavailable.

**Nothing updates automatically.** Confirm a token is saved, **Monthly** is selected, and the Matomo cron job or WP-Cron is running.

## License

GPL v3.

## Support

Website: https://www.ip2location.com

Email: support@ip2location.com

Issues: https://github.com/ip2location/ip2location-piwik/issues

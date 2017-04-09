[&raquo; Requiem Wiki](https://github.com/xtrmstep/requiem/wiki)
***
# Main
The Settings service provides a single point to configure the crawler. The crawler uses the service to initialize itself during startup.
Now the service allows to configure:

1. Crawler general settings
2. Seed URLs
3. Extraction rules

The settings are common for all URLs.

# Roadmap
1. Extraction rules per domain
2. Monitoring of the crawler
   1. URL Frontier. Read only view of the crawling progress, found URLs and date of updates.
   2. Ad-Hoc extraction rules per domains. Extraction rules for domains not in Seed URLs list.
   3. Crawling errors log
3. Authorization
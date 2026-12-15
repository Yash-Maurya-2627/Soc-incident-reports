# Incident Report: Dental Clinic Server

> Practice exercise. I used my Ubuntu laptop as the "server". I used an AI tutor to check my wording. The investigation and findings are mine.

The server slowed down at midnight.

## Step 1: Logs
The logs are in `/var/log`. I checked `auth.log` and `syslog`. Nothing suspicious was found. The only "Failed password" match was my own sudo command.

## Step 2: Logins at night
No logins were found at that time (03:00 to 03:59). To make sure my filter worked, I searched 17:00 to 17:59, and my own logins showed up there.

## Step 3: New users
Only root and the user had login access. No trace of a third user was found.

## Step 4: Strange programs (CPU and RAM)
I checked the processes using CPU and RAM. No suspicious process was found.

## Step 5: Ports
Only TCP ports 53 and 631 were listening, on localhost, so they cannot be reached from outside. UDP port 5353 was open on all interfaces. It was `avahi-daemon`, Ubuntu's default service for local network discovery.

## Step 6: /tmp folder
I checked the `/tmp` folder. No suspicious executable file was found.

## Conclusion
According to the checks that were done, no evidence of compromise was found.

The server might have slowed down because of a sudden increase in website visitors. This needs to be verified by reviewing the web server logs.

## Limitations
- Web server logs were not checked, so the slowness is not explained.
- The process list shows the time I checked, not midnight.
- Log times used mixed timezones.

## Recommendations
1. Review web server access logs for a traffic spike.
2. Ask the hosting provider about resource limits and network status.
3. Apply pending updates and set up monitoring (CPU, RAM, response time).
4. Disable `avahi-daemon` on a server if local network discovery is not needed.

## What I learned
My first process sort gave a wrong result because I forgot the `-` in `--sort`, so the list was upside down. I also learned to test my filter on a known time (17:00) before trusting an empty result.

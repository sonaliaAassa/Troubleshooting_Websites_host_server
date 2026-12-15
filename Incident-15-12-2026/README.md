INCIDENT REPORT 15-12-2026 Security Incident

> This case study is for educational and professional portfolio
> purposes. Identifying information has been anonymized to
> protect client confidentiality.


Written By : Sonali
Date: 15-12-2026
Website: https://example.com
Investigation started at: 11:00 am

1. SUMMARY
Wp-content > plugin , has extra folders which aren't showing in front, and they contain malicious code, after reading them, I find this when I was looking at other shared hosting.

2. TIMELINE
[15-12-2026 / 11:00 am] Found files in the plugins of the example website, after inspecting them, files seems to be more aligned with yesterday incidents, same files I opened and read them, half of them were empty and only one had a js file, the code inside is a malicious JavaScript injector. It hides itself from logged-in WordPress administrators, then loads remote configuration from Cloudflare Workers. If the remote servers approve the visitor, it injects a full-screen invisible iframe over the website. It also sends visitor data to an external tracking server (ssn-api.com) and limits how often the overlay appears using cookies. The purpose is to display unwanted content (ads, scams, or phishing) to regular visitors while remaining hidden from the site owner.
After identifying the malicious JavaScript, I performed the following checks and found no traces of the code:
Database search (wp_options and wp_posts tables) for strings such as masqrad, westynvillegasnfrs, fpie_frame, and ssn-api.com → No results
Theme files:
footer.php → No suspicious code found during inspection (standard Avada code)
header.php → No suspicious code found during inspection (standard Avada code)
I also discovered an unauthorized user login on 10 December 2026. However, I couldn't confirm whether this was the original entry point, since the suspicious administrator account was registered on 2 December 2026.

[15-12-2026 / 11:30 am] Checking out the user logged in,  Checking the unauthorized user through SSH. Ran the command wp user list --fields=ID,user_login,user_email,user_registered,roles.

Found the following user:

ID: 6

Username: admindefault

Email: automation@example.com

Registered: 02-12-2026, 00:10:16

Role: Administrator

The username and email pattern are similar to the incident found yesterday, but this is a different website.
After removing the suspicious plugins, I ran wp core verify-checksums --include-root. Some extra files were reported, but WordPress core successfully passed verification.
Also checked the plugins using wp plugin verify-checksums --all --strict. No suspicious modifications were reported in the verified plugins.

3. ACTIONS TAKEN
Removed suspicious plugins.
Checked WordPress core files.
Checked plugin integrity.
Searched the database for malicious code.
Inspected theme files.

4. ROOT CAUSE
Unknown. The unauthorized administrator account could be related to the malicious code, but the original entry point has not been confirmed.

5. LIMITATIONS
Unable to confirm the original method of attack.
Checksum verification does not cover every website file.
Connection with yesterday's incident is not confirmed.

6. CURRENT STATUS
Initial cleanup completed. Further verification and monitoring required.

# Unable to create a new page in WordPress

**Date:** 15-12-2026  
**Status:** Database repaired and new page creation tested successfully.

## Summary

This was the same website where I had resolved a fatal error after a WordPress update. When I tried to create a new page, WordPress was showing multiple warnings and a fatal error. The Avada options and back-end builder were also not working, but I decided to check the database issue first.

## Error

```text
Warning: Attempt to read property "post_type" on null
Warning: Attempt to read property "ID" on null
Fatal error: Attempt to assign property "post_content" on null
```

The fatal error was coming from `wp-admin/includes/post.php` when WordPress was trying to create a new page.

## Investigation

### 1. Checked the posts table

I opened phpMyAdmin and checked the ID column in the `wp_posts` table.

```sql
SHOW COLUMNS FROM wp_posts LIKE 'ID';
```

I found that both the primary key and auto increment were missing from the ID column.

| Field | Key | Extra |
| --- | --- | --- |
| ID | Missing | Missing |

Auto increment is what automatically gives a new ID to each page or post when it is created.

### 2. Checked for duplicate IDs

```sql
SELECT ID, COUNT(*) AS total
FROM wp_posts
GROUP BY ID
HAVING COUNT(*) > 1 OR ID = 0;
```

The query showed 19 records with ID 0. I wanted to know what these records were before making any changes.

```sql
SELECT ID, post_title, post_type, post_status, post_date
FROM wp_posts
WHERE ID = 0;
```

There were 13 revisions, 5 auto drafts and 1 attachment. Some of the revisions were from September, which means the database issue may have been present before the WordPress update.

### 3. Checked if other tables were using ID 0

```sql
SELECT COUNT(*) FROM wp_postmeta WHERE post_id = 0;
SELECT COUNT(*) FROM wp_comments WHERE comment_post_ID = 0;
SELECT COUNT(*) FROM wp_term_relationships WHERE object_id = 0;
```

All three checks returned 0 at that time.

I also checked the highest existing ID and the indexes of the posts table.

```sql
SELECT MAX(ID) AS highest_id FROM wp_posts;
SHOW INDEX FROM wp_posts;
```

The highest ID was 820 and there was no primary key on the ID column.

## What I did to resolve it

I decided to keep the existing records instead of deleting them. I assigned new IDs from 821 to 839 to the 19 records, one at a time.

Example of the query I used:

```sql
UPDATE wp_posts SET ID = 821 WHERE ID = 0 LIMIT 1;
```

When I checked again, another record had ID 0. This time it was a Global Styles record called Custom Styles. I assigned it ID 840. Another auto draft was then created with ID 0.

I realized that even if I kept changing the IDs, WordPress could keep creating new records with ID 0 because auto increment was still missing.

I created a temporary `.maintenance` file in the WordPress root directory to stop normal website activity while I completed the repair. I then assigned ID 841 to the remaining auto draft.

```sql
UPDATE wp_posts
SET ID = 841
WHERE ID = 0 AND post_status = 'auto-draft'
LIMIT 1;
```

I checked again for zero and duplicate IDs. This time the query returned no records.

After that I restored the primary key and auto increment.

```sql
ALTER TABLE wp_posts
MODIFY ID BIGINT(20) UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY;
```

## Verification and result

I checked the ID column again.

```sql
SHOW COLUMNS FROM wp_posts LIKE 'ID';
```

| Field | Type | Null | Key | Extra |
| --- | --- | --- | --- | --- |
| ID | bigint(20) unsigned | NO | PRI | auto_increment |

After the repair I tested creating a new page. The page was created and published successfully with ID 842. The fatal error was no longer stopping new page creation.

## What I learned

The error was showing in WordPress PHP files, but the problem was with the database. WordPress was not able to give new pages a valid ID. Changing the PHP files would not have fixed that.

I also learned why fixing the existing records was not enough. I had to fix the structure of the table so that the same issue would not keep happening.

## Other issue found

Avada Live Builder was working, but the back-end builder and Avada Options were not responding. I checked the browser console and found this JavaScript error:

```text
Uncaught TypeError: jQuery(...).awbColorPicker is not a function
```

This was still under investigation when I documented the database repair. I have not confirmed why the Avada function was unavailable or why the database attributes were missing in the first place.

## Notes

I used AI guidance during the investigation and executed and tested the queries myself. These queries describe this particular case and should not be run on another website without checking its data, references and table structure first. Take a complete database backup before making changes. The checks above do not cover all possible references in plugin settings or other tables.

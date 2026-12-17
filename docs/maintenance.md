# Maintaining the Kling 4.5 gallery

## Where to start

Use [the collection scope](collection-scope.md) to assess a source and [the media policy](media-policy.md) to prepare its files. Keep research exports, drafts, credentials and downloaded media outside Git.

The [case records](../data/use-cases.json) hold the English copy, stable post ID, account, source URLs, publication date, category, type, prompt text where available and public media. The [gallery map](../data/content-layout.json) connects each record to a card and its translated pages. Keep [the CSV](../data/use-cases.csv) and [source index](../data/use-cases.md) in sync with the records.

## Adding or correcting a case

1. Confirm the original post, posting account, UTC date and visible evidence. Compare the source, output and individual clips with existing entries, especially for split-screen comparisons. Link both originals when pairing posts.
2. Choose an existing category and a type from [the configuration](../data/usecase-update-config.json). Preserve existing IDs and paths. For a new entry, take the next unused positive number. Keep the same sequence in every language.
3. Write a short descriptive title, a specific viewing task and a note about the source. Distinguish the author’s statements from visible detail. Record other tools or edits. Include exact input text only with public evidence and preserve its UTF-8 bytes between unlabelled fences.
4. Keep all approved original attachments. Give each video a separate poster and full playback link. Use a distinct animated preview for every video case. Link each GIF to the EvoLink model page using `presentation.case_preview_link` from the configuration. Keep the localized **Use Case** link pointed at the corresponding case page. The title and handle link to the original post and profile. Place the posters for a two-post comparison in one row and label both columns. Verify each public R2 link against the approved file. The shared cover follows the `shared-r2` policy across all editions.
5. Update the English gallery and case pages. Translate titles, observations, navigation and playback labels in the ten other editions. Preserve the source URLs, author, dates, type values, prompt bytes, media and card anchors. Update counts, the credit paragraph and [the update log](update-log.md).
6. Run `python3 scripts/verify_repo.py --english-only` and then `python3 scripts/verify_repo.py` from a clean checkout with Python 3.10 or later. Run `git diff --check`. The local tests use the standard library and require no credentials.
7. Check the rendered desktop and phone views. Follow the gallery links, load the GIFs, play each complete video and verify the published media against its source. Check both directions of the navigation in every edition.

## Correcting a source

Keep the stable case number and post identifier for editorial corrections. When a rights request affects an attachment, review every edition, the data exports and the hosted file. Explain the correction in the update log without disclosing personal information.

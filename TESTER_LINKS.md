# Send a reviewer link

An HTTPS service and the complete private study package are necessary.
See the [Render deployment procedure](RENDER_DEPLOY.md) for the procedure.

## Prepare the study

1. Authorize Render to access the repository.
2. Examine the approved Blueprint for the small service with 2 GB of memory.
3. Deploy the Blueprint from `main` if there is no service.
4. Open `/setup` on the HTTPS service.
5. Enter the private `STROKESENSE_OWNER_KEY` from the Render environment.
6. Upload the complete `StrokeSense-Eights-Review.zip` package with seven recordings.
7. Set `STROKESENSE_EXPECTED_CLIPS` to seven for this study.

## Send the invitation

1. Open `/owner` and enter the owner key.
2. Click “Generate tester link.”
3. Click “Copy tester link.”
4. Send the invitation only to the five testers.

**CAUTION:** Keep videos and credentials out of GitHub. Keep the owner dashboard link and key private.
These items can give other persons access to private data.

The service checks for seven recordings, seven reports or diagnostics, original video,
the specified overlays, and posters. A diagnostic that reports no analysis does not need an overlay. Missing files or a change to the catalog prevent
link generation. The checks make sure that the files are available. They give no measure of analysis accuracy.

Keep the configured clip count and participant responses for each existing study.

## Open the study as a tester

The invitation opens the hosted Reports library. The service exchanges the signed
invitation for a secure cookie. Each tester gives consent and gets an isolated session. A browser is sufficient.

1. Select “Open report” to examine the saved report or diagnostic.
2. Select “Review video” to see the video.
3. Select the source or annotated video.
4. Complete the aspect assessments, technical judgments and report quality questions.
5. To measure cadence manually, count catches one after the other for a rower you can see.

The site restores saved answers after a reload. Only the owner can export responses.
The owner can export technical results as CSV or JSON.

The hosted root redirects to `/library`. An existing `/?clip=...` link keeps its clip
selection. The library opens reports from the catalog.

## Access controls

The invitation gives access to anyone with the link for seven days. The token is
in the URL fragment. The page removes the fragment from browser history before it
sends the token in a POST request.

Make a backup before you change the live configuration. A change to the reviewer-code
secret cancels existing invitations and cookies. Saved feedback stays in the study.

## Check the live service

1. Open the public address from a different device or network.
2. Examine the seven original videos, overlays and reports.
3. Save an aspect assessment, the quality answers, the technical judgments and a manual count.
4. Restart the Render service.
5. Check that the service restores the saved answers and owner exports.
6. Withdraw the test responses before you collect participant data.

## Software tests

```sh
python -m unittest discover -s strokesense/hosting_tests -p 'test_*.py' -v
python strokesense/hosting_tests/browser_tester_links.py
python strokesense/quality.py
```

The HTTP tests check token expiration, token changes, request origin and owner access.
They also check report selection, missing assets, reviewer data and library routing.
The browser test uses a TLS Uvicorn service, Chrome, synthetic MP4 videos, ten
synthetic reports and five browser sessions. It checks video playback, seek controls,
report links, ratings, reloads and private exports. CI uses FFmpeg to make the videos.
A missing dependency causes the test to fail.

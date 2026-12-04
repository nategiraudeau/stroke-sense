# Reviewer study

The private study package contains seven clips of eight-person crews.
It also contains saved reports and annotated videos. The reviewer app shows
these files without new video analysis.

## Open the study on your computer

Extract `StrokeSense-Eights-Review.zip` to a private folder. Start the app
from `strokesense/`.

```sh
python -m strokesense.feedback --pack /path/to/StrokeSense-Eights-Review/study --port 8767
```

Open the address that the app shows. Keep the `.feedback` folder
private. It contains participant responses.

## Host the study on Render

**CAUTION:** Get permission to show the clips. Get approval for the Render costs before deployment.

1. Select the repository and branch in Render.

2. Use [the Blueprint](../render.yaml).

3. Set `STROKESENSE_EXPECTED_CLIPS` to the number of clips in the package.

4. Open `/setup` on the HTTPS service.

5. Enter `STROKESENSE_OWNER_KEY` from the Render environment.

6. Upload the complete study ZIP.

Keep `/var/data/study/.feedback` on the Render disk.
If you use a different domain, set `STROKESENSE_PUBLIC_ORIGIN` to its full HTTPS origin.
If the host rejects the upload, transfer the ZIP to `/var/data/study-upload.zip`
with authenticated SCP. Use this command in the Render shell.

```sh
python -m strokesense.feedback_pack --archive /var/data/study-upload.zip --data-dir /var/data --permission-confirmed
```

### Check access

1. Check the clip count and `study_ready` at `/healthz`.

2. Check video playback and the reports from a different device.

3. Save test responses.

4. Start the service again.

5. Check the saved responses and owner exports.

6. Withdraw the test responses.

### Send the link

1. Open `/owner`.

2. Select “Generate tester link”.

3. Select “Copy tester link”.

4. Send the link only to the reviewers.

The link gives access for seven days. Keep the owner key private.

## Measure report usefulness

1. Record the consent and role of each participant. Record if the participant was a coach.

2. Give each participant an ID.

3. Keep the ID list in a private location.

4. Use a stopwatch to time a review without the report.

5. Time an equivalent review with the report.

6. Record which cues helped the participant.

7. Compare the fault labels from the rower and the coach. Do not show one set of labels to the other reviewer.

Use the [CSV template](alpha_validation_7_template.csv). Do not include estimates,
records without consent, withdrawn records, or `cannot_judge` responses in
the applicable measures. Give the count and denominator for each measure.

Compare the study results with these values.

- A decrease of 30% or more in median review time.
- Report usefulness of 70% or more.
- Agreement of 75% or more on technique labels.

Synthetic software tests give no measure of these values.

From `strokesense/`, check the CSV with this command.

```sh
python -m strokesense.alpha_validation --csv ../docs/alpha_validation_7_template.csv
```

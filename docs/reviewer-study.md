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

Use a web service for the reviewer app. The two Render Blueprints in this
repository start the analysis demo.

From `strokesense/`, install `requirements-hosted.txt`. Use this start command
with one worker.

```sh
uvicorn strokesense.feedback_hosted:create_app --factory --host 0.0.0.0 --port "$PORT" --workers 1
```

Mount a Render disk at `/var/data`. Keep `/var/data/study/.feedback` on this disk.

| Variable | Value |
| --- | --- |
| `STROKESENSE_OWNER_KEY` | A private key of 32 to 256 characters |
| `STROKESENSE_REVIEW_CODE` | A different private value of 16 to 256 characters |
| `STROKESENSE_EXPECTED_CLIPS` | The clip count in the package. The default is seven. |
| `STROKESENSE_PUBLIC_ORIGIN` | The HTTPS origin if it is different from `RENDER_EXTERNAL_URL` |

Open `/setup` on the HTTPS service. Enter the owner key. Upload the study ZIP.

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

The link gives access to the study for seven days. Keep the owner key private.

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

The tool uses stopwatch times only if both times are available for the same
participant. It reports median times and counts for `detail_preserved` and
`actionable`. Use the fault labels to calculate agreement.

From `strokesense/`, check the CSV with this command.

```sh
python -m strokesense.alpha_validation --csv ../docs/alpha_validation_7_template.csv
```

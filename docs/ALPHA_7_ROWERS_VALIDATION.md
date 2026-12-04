# StrokeSense pilot study

This study tests whether rowers and coaches can review video faster with the
StrokeSense report. It also measures the usefulness of the report and agreement
between rowers and coaches.

The study plan specifies seven form reviewers. Two have coaching experience.
The software study uses seven clips of eight-person crews, with a total time
of 124 seconds. The clip count gives no information about the number of completed
reviews.

## Collect the data

**CAUTION:** Keep names, contact details, video permissions and review responses
out of public GitHub repositories. Public files can disclose participant data.

1. Record each participant's consent, ID, role and coaching experience.
2. Record the clip and the review order for each participant.
3. Keep the participant ID list in a private location with access controls.

### Measure the time

1. Ask each participant to review the original video without the StrokeSense report.
2. Use a stopwatch to measure the review time.
3. Record the participant's judgments about faults and timing.
4. Ask the participant to do an equivalent task with the StrokeSense report.
5. Record the time for the second review.
6. Record the participant's corrections and if the report kept useful coaching detail.

### Collect feedback

1. Ask if the report gave the participant a step to do.
2. Ask which cue was useful, incorrect or missing.
3. Ask if the participant would use the report again and what they would change first.

Use the [blank CSV template](alpha_validation_7_template.csv). The IDs
`R01` to `R07` are placeholders. Quote feedback only with consent.
Remove identifying information before you share it.

## Calculate the results

| Measure | Method | Target |
|---|---|---:|
| Review time reduction | Divide the difference between the two median times by the median manual review time. Multiply by 100. | Minimum 30% |
| Report usefulness | Calculate the percentage of rowers and coaches who reported that the report was useful. Include only those who answered. | Minimum 70% |
| Rower and coach agreement | Compare eligible pairs of independent collegiate rower and coach judgments for each fault opportunity. Show the denominator. | Minimum 75% |

Report how many respondents said that the report kept useful detail. Report the
percentage who found a step to do for each reviewer role. Do not include estimates, records without consent, withdrawn records or
`cannot_judge` responses in the applicable measurements. Report the number of exclusions.

## Check the CSV

From `strokesense/`, start the validation tool:

```sh
python -m strokesense.alpha_validation --csv ../docs/alpha_validation_7_template.csv
```

To test the tool, start the offline tests:

```sh
python -m unittest discover -s tests -p test_alpha_validation.py -v
```

The tool leaves empty answers blank in the measurements. The repository contains
no completed participant responses or paired stopwatch results. The software
tests give no evidence that the study meets its targets.

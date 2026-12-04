<div align="center">
  <a href="https://strokesense-review.vercel.app/"><img src="website-aws-dev/assets/favicon.svg" alt="StrokeSense logo" width="72" height="72"></a>
</div>

# StrokeSense

StrokeSense examines rowing video from one camera. It gives you an annotated
video and an HTML report with stroke rate, body angles, and catch timing.

- [Try the free demo](https://strokesense-review.vercel.app/demos/)
- [Analyze your video](https://strokesense-review.vercel.app/)

![An annotated video of eight rowers](docs/readme/annotated-crew.gif)

## Analyze a video

1. Record the crew from the side of the boat.

2. Keep the full crew in the frame.

3. Sign in with Google.

4. Select an MP4, MOV, or WebM file of 100 MB or less.

5. Select “Start analysis”.

To try the prepared 20-second clip, select “Try the demo video”. The demo does
not use a Google account.

![The analysis page with a video and controls](docs/readme/analyzer.jpg)

## Examine the results

- Play the annotated video to see the skeleton and stroke phase for each rower.
- Select a rower to see the catch, finish, and frames with technique flags.
- Read the report for the boat stroke rate, body angles, and crew timing.
- Download the HTML report to keep a copy.

![Frames for one rower](docs/readme/rower-frames.jpg)

The catch timing chart shows the offset of each rower from the crew median.
The bars show the mean offsets. The whiskers show the range across strokes.
An offset below zero shows a catch before the crew median.

![Catch timing for eight rowers](docs/readme/catch-timing.png)

## Data and limits

Each account can start 15 analyses each UTC day and 50 each UTC month.
The demo has a total limit of 50 each UTC day and 250 each UTC month.
StrokeSense keeps account reports for three days. Open “My Analyses” to see
your reports.

YOLO11n-pose finds body joints in the video. StrokeSense selects the crew,
estimates stroke phases, and checks for possible faults.
Qwen can give coaching cues from the measurements. A coach must examine
the report and the video before they use these cues.

Camera angle and overlap between rowers can cause errors. The IDs
`R1` to `R8` identify model tracks. Use the video to identify the seats.

**CAUTION:** Get permission before you upload a video. Keep private videos and
reports out of public repositories.

## Documentation

- [Local analysis and tests](strokesense/README.md)
- [Website build and configuration](website-aws-dev/README.md)
- [AWS deployment and API](infra/aws/README.md)
- [Reviewer study](docs/reviewer-study.md)

The rowing photos on the website are from Unsplash. The analysis images in
this README come from the public demo.

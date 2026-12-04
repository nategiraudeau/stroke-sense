# Local analysis

Use Python 3.10 as the minimum version. The CLI uses the CPU and downloads the ONNX model if necessary.
Install FFmpeg for annotated MP4 output. Without an FFmpeg encoder, the CLI can write the HTML report and metrics.

## Install on macOS or Linux

```sh
cd strokesense
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Install on Windows

```powershell
cd strokesense
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## Analyze a clip

Start these commands from `strokesense/` with the virtual environment active.

For a crew video, use this command to analyze 30 seconds from 0:05.

```sh
python -m strokesense.cli path/to/crew.mp4 --start 5 --duration 30
```

For one rower on an erg, use this command.

```sh
python -m strokesense.cli path/to/erg.mp4 --single
```

Open `report.html` in the clip folder in `results/`. Look in the same folder
for `metrics.json` and the annotated MP4, if available. The CLI uses saved
pose detections if the input, model, and settings are the same. Use `--fresh`
to do pose analysis again.

## Open the private library

```sh
python -m strokesense.library --port 8766
```

Open [the local library](http://127.0.0.1:8766/library). Import a video that you have permission to analyze. Select the crew if the report must include
only one boat. Use the library to open reports and examine saved evidence.

**CAUTION:** Keep the server on the loopback address. Keep the registry and
results private. The SQLite registry can contain source paths and consent records.

## Check the software

Start these commands from `strokesense/`. The first command installs the CI dependencies.

```sh
python -m pip install -r requirements-demo-hosted.txt -c constraints-aws-cpu.txt
python quality.py
```

Use `python quality.py --doctor` to check the local installation without a model download.

The offline tests use synthetic input. To measure accuracy, use labels from source video. Do not use model output to make the labels. See the [reviewer study](../docs/reviewer-study.md).

For the offline tools, use these commands.

```sh
python -m strokesense.evaluation --help
python -m strokesense.coaching_cli --help
python -m strokesense.registry --help
```

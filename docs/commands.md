# CLI commands

Examples run from the repository root. Replace `printer.example` with the printer's LAN address:

```sh
export BAMBU_HOST=printer.example
```

Use `--host` on an individual command to override that value. `--serial YOUR_PRINTER_SERIAL` or `BAMBU_SERIAL` selects a saved printer when Studio knows more than one. Access codes still come from your existing Studio configuration; none belongs in arguments or environment variables.

## Discover and inspect

```sh
python3 bambu.py printers
python3 bambu.py history --limit 10
python3 bambu.py status
python3 bambu.py status --json
python3 bambu.py inspect part.gcode.3mf
python3 bambu.py check part.gcode.3mf --tray 1
python3 bambu.py check statue.gcode.3mf --ams-map B3,B1,B2,A4,A2,A1,B4,A3
```

`printers` discovers saved identities in Studio's two access-code maps. It reveals serials, not code values. It does not scan the network or infer an address. `history` fetches your recent Bambu Handy / Studio cloud print task records using your signed-in Bambu Studio session without opening a printer LAN connection. `inspect` is offline; `check` verifies the live printer's identity/model and compares the slice with a fresh idle state, AMS/external material and nozzle diameter, and logs any printer-reported build plate (plus `--report` telemetry) as a non-blocking diagnostic note so markerless third-party plates and un-scanned swaps are not rejected. Supported slices target H2D (physical nozzle `1` = left, `0` = right, matched against live AMS buffer routing or `ext-l`/`ext-r`), P1S or A1 mini and use a 0.4 mm nozzle. They contain one used filament with slice ID 1 (select it with `--tray`), or several used filaments mapped with `--ams-map`. Unused project filament presets are allowed on P1S and A1 mini when mapped to its single extruder.

`--ams-map` takes one slot per used filament, in filament order, as `A1`..`D4`, tray numbers `0`..`15`, or external spools (`ext`, `ext-l`/`254`, `ext-r`/`255`). For every filament, `check` and `print` require the slot to be loaded with the filament's material, to report the filament's sliced colour (`--allow-color-mismatch` relaxes only this), and on H2D to feed the filament's sliced nozzle; a slot may not appear twice. Because Bambu printers can keep a stale external-spool filament tag cached after you reconnect an AMS tube, `check` and `print` also refuse external slots (`ext`, `ext-l`/`ext-r`, `--no-ams`, or `--ams-map` external entries) when an unused AMS slot on that same nozzle already holds matching filament, unless you pass `--force-external`. The mapping is sent the way Studio sends it: per project filament, a tray number, an `{ams_id, slot_id}` pair (`{254, 0}` or `{255, 0}` for external spools) and a nozzle id, with `-1` / `{255, 255}` for project filaments the plate does not use. A plate sliced by the Studio CLI often has an empty plate `printer_model_id`; the project's printer model is used then.

`status` works while printing and needs no local file. Human output includes the job, progress, layer, remaining time, bed temperature, AMS trays, nozzle configuration and printer-reported build plate (decoding verified plate IDs such as `P0101` = `Textured PEI Plate` and keeping unverified IDs raw, plus `buildplate_marker_detector` on/off when reported). JSON retains the raw reported plate fields under `plate` (with `name` and `bed_type` added only when `cur_id` is verified) alongside `buildplate_marker_detector` and the printer's generic nozzle-temperature fields without assuming which side they represent.

## Follow a job

```sh
python3 bambu.py watch --until-done
python3 bambu.py watch --job part.gcode --until-done --timeout 7200 --json
python3 bambu.py watch --count 3 --interval 5
```

Plain `watch` prints changed snapshots until its deadline or Ctrl-C. JSON mode emits every sample as JSON Lines. Defaults are five seconds between requests and a one-hour deadline; `--timeout 0` removes the deadline. Monitoring waits when another local command holds the printer lock, then resumes without retrying that command. This is a foreground command, not a background service.

`--until-done` captures the current active job and stops if another job replaces it. With `--job`, the exact name must match. A stale `FINISH` from an earlier job is not silently treated as a new successful print. A specifically named already-finished job may return immediately. Deadlines are checked between network requests; a stalled request can delay exit by the adapter's connection timeout.

`FINISH` returns 0, `FAILED` or an unsuccessful idle ending returns 1, and a deadline or sample limit reached before completion returns 3. A changed/mismatched job returns 2. Ctrl-C ends monitoring without controlling the printer.

## Upload without starting

```sh
python3 bambu.py upload part.gcode.3mf
python3 bambu.py upload part.gcode.3mf --name /cache/review-part.gcode.3mf
```

Upload validates the sliced file, requires an idle printer, transfers through certificate-validated FTPS, and downloads the full remote file to compare its length and MD5. An identical destination is reused. Different existing contents are refused; choose a new name. The destination directory must already exist. Upload never sends a print command and does not require the intended material to be loaded yet.

## Manage printer storage

```sh
python3 bambu.py files list
python3 bambu.py files list --directory /cache --json
python3 bambu.py files download /part.gcode.3mf ./saved-part.gcode.3mf
python3 bambu.py files rename /part.gcode.3mf /renamed-part.gcode.3mf
python3 bambu.py files delete /renamed-part.gcode.3mf --yes
```

Paths may point into existing directories and may contain spaces when quoted. Traversal segments, control characters and wildcards are rejected. On firmware without MLSD, listing falls back to NLST plus binary-mode SIZE; entries whose type cannot be established are labeled `unknown`.

Downloads can read regular files and work while printing. The local parent directory must exist. A download is written to a temporary file, checked against remote metadata and length, then installed without overwriting any existing destination. It returns a local MD5. An interrupted transfer does not leave a partial final file.

Renaming and deleting are limited to sliced `.gcode.3mf` files and require an idle printer. Rename refuses an occupied destination and compares the full file hash before/after. Delete requires `--yes`, applies to one exact file, and verifies its disappearance. There is no recursive deletion or remote overwrite option. Deletion has no trash/recovery mechanism.

Local per-printer locks coordinate this account's commands only. Another client can still change printer state or storage during an operation; this is not a distributed locking protocol.

## Start and control a job

```sh
python3 bambu.py print part.gcode.3mf --tray 1
python3 bambu.py print statue.gcode.3mf --ams-map B3,B1,B2,A4,A2,A1,B4,A3
python3 bambu.py pause --job part.gcode --yes
python3 bambu.py resume --job part.gcode --yes
python3 bambu.py cancel --job part.gcode --yes
python3 bambu.py skip --job part --file part.gcode.3mf --object bracket --yes
python3 bambu.py skip --job part --object-id 105 --yes
python3 bambu.py bed-temp 55
```

`bed-temp` sets the target bed temperature (`0..120` C) with a single `gcode_line` (`M140 S<temp>`) command and waits for post-dispatch telemetry to report `bed_target_temper` matching the target. If a job is active, pass `--job` with the exact job name from `status`.

`print` uses the original sender, including its receipt written before dispatch, file/nozzle/material checks and matching-job start confirmation. `--repeat` deliberately allows another attempt for a previously submitted file. The printer's camera timelapse is recorded by default; `--no-timelapse` skips it for that job. The original `send_h2d_print.py FILE --host HOST --start` form remains supported.

Pause requires `RUNNING`; resume requires `PAUSE` and a reported zero print-error value; cancel accepts `PREPARE`, `RUNNING` or `PAUSE`. All three require an exact job name and `--yes`. The native helper rechecks the job and permitted state after certificate initialization and before dispatch. These checks do not override the printer's interlocks or resolve physical faults.

Each control is sent once. Confirmation requires both a matching command/sequence acknowledgment and post-dispatch telemetry: `PAUSE`, `RUNNING`, or `IDLE`/`FAILED` respectively. A naturally completed `FINISH` is not reported as a successful cancel. Missing evidence returns an uncertain result; inspect status before deciding whether to try again. The CLI never retries a control automatically.

Pause/resume/cancel pass the compiled fake-plugin tests on both platforms and have been verified on a physical P1S through Linux Docker, including resumed layer progress and independent confirmation after cancellation. See [validation scope](validation.md) for versions and remaining limits.

`skip` drops one or more objects from the current job, for example a part that came loose, while the others keep printing. Objects are named by the `identify_id` the slicer writes to the file's `Metadata/slice_info.config` (the same ids as the G-code object labels). `--file` takes the job's local `.gcode.3mf`: it turns `--object` names into ids (exact name, or without the slicer's `00_` prefix and `.stl`), rejects ids that are not on the plate, refuses to skip every object (use `cancel`), and requires the file name to match `--job`. With `--object-id` alone the ids are not checked against the job, so prefer `--file`. All of this happens before credentials are loaded.

Skip requires the exact job name, `--yes`, and a job that is `RUNNING` or `PAUSE`; the native helper rechecks both after certificate initialization. Objects the printer already lists as skipped are not sent again. The command is sent once; success requires post-dispatch telemetry for the same job whose `s_obj` list contains every requested id (the helper re-requests full status every 3 seconds while it waits), and a matching `FAIL` reply counts as rejection. Skipping does not resume a paused job: run `resume` afterwards. `status` shows the printer's list as `skipped_objects`. The skip message is `{"print":{"command":"skip_objects","obj_list":[ids],"sequence_id":"..."}}`; the helper refuses any other field, an empty list, more than 64 ids, or non-positive ids.

The wire command shapes follow [Bambu Studio v02.08.02.61's task-control implementation](https://github.com/bambulab/BambuStudio/blob/v02.08.02.61/src/slic3r/GUI/DeviceManager.cpp#L1418-L1460): `pause`, `resume`, and `stop`, with an empty `param` and a sequence ID.

## Output and exit codes

All commands accept `--json` and `--report PATH` after the command name (after the file subcommand for `files`). Reports use mode 0600 and contain the latest result; watch replaces its report with the newest snapshot/event. Keep stdout/stderr separate when consuming JSON. Diagnostic errors go to stderr; print/check progress moves to stderr in JSON mode.

| Exit | Meaning |
| --- | --- |
| 0 | Requested operation or bounded observation succeeded |
| 1 | A followed job ended unsuccessfully |
| 2 | Invalid input, rejected operation, connection error or unconfirmed command |
| 3 | Watch deadline/sample limit before requested completion |
| 130 | Interrupted by the user |

Reports and output exclude access codes and tokens, but may contain private filenames, material information and saved printer identities. Review before sharing. Persistent submission/control receipts are in `~/Library/Caches/h2d-headless/`.

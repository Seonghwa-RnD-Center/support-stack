---
name: support-3d-model
description: Build a 3D model (STEP file and an isometric PNG) of a pipe support clamp through the support 3D modeling API. Takes a clamp ITEM or special ITEM name and optional dimension changes written as a plain Korean or English sentence, such as "PCSC-60-123 타입 3D 모델링 만들어줘" or "PCHDC-400-L 의 E값 700으로, W를 150으로 늘려서 3D 모델링 만들어줘". Only clamps (PC* types) are supported for now. Use when the user asks for a 3D model, 3D modeling, or a STEP file of a clamp or support ITEM.
allowed-tools: Bash(curl:*)
---

# Clamp 3D model

Only clamps are supported for now. The supported types are the PC* clamp types that `GET /v1/types` lists. For any other support type, say that the API models clamps only, and stop.

Take every dimension, base item, warning, and file from the API response. Never fill in a value or a file yourself.

## API

- Base URL: `${SUPPORT_3D_API_URL:-http://2PMAI.seonghwa.co.kr:5060}`. This is the company server, reachable only from the company network.
- To use a server you run yourself, set `SUPPORT_3D_API_URL=http://localhost:5060`.
- `GET /v1/items/<ITEM>` resolves a name without building: base item, status, notes, and the editable inputs with their current values.
- `POST /v1/models` builds the model. One build takes a few seconds, and the server builds one model at a time.
- `GET /v1/types` lists the supported types, each with an example ITEM.

```bash
curl -sS -X POST "${SUPPORT_3D_API_URL:-http://2PMAI.seonghwa.co.kr:5060}/v1/models" \
  -H 'Content-Type: application/json' \
  -d '{"item": "<ITEM>", "set": {"<input>": <number>}}'
```

## Procedure

1. Read one ITEM name and the requested changes from the sentence. "E값 700으로" and "E를 700으로 늘려서" both mean `"E": 700`. A name that already carries changes (`<ITEM>-E<value>-W<value>`) works as the ITEM alone.
2. If an input name in the sentence is unclear, call `GET /v1/items/<ITEM>` and match it against `inputs[].name`. The API itself maps a name that differs only in case when exactly one input matches, and reports it in `renamed`.
3. Send `POST /v1/models` with `item` and `set`. Leave out `set` when nothing changes. Send numbers as JSON numbers and text values (such as `Material`) as strings.
4. Download the files into the current directory. The `files` values are paths on the same base URL.

```bash
curl -sS -o "<type>.step" "${SUPPORT_3D_API_URL:-http://2PMAI.seonghwa.co.kr:5060}<files[assembly.step]>"
curl -sS -o "<type>_iso.png" "${SUPPORT_3D_API_URL:-http://2PMAI.seonghwa.co.kr:5060}<files[view_iso.png]>"
```

5. On an error, show `detail` as it is. Do not retry with values you guessed.
   - 404: the ITEM was not found. Offer `candidates` when there are any.
   - 422: an input name is not editable (offer `editable`), the dimension checks refused a value, or the type has no 3D model.
   - 500: the model build failed.
   - Connection refused: tell the user to check that they are on the company network and that support-3d-modeling-api is running on the company server. The backend repository's `support-3d-modeling-api/README.md` explains how to run it.

## Answer format

- `type` and the paths of the saved STEP and PNG files.
- Base item: `base.item` (`base.table`).
- Status `ok`, or `유추`. For `유추`, say that the API inferred the base item and the changed values from the name, list every `notes` line, and ask the user to check them before use.
- Applied values: `applied`. Mention each `renamed` pair (for example `W` to `w`).
- Warnings: each `warnings` line, or "none".
- Interferences: each `a` and `b` with `volume_mm3`, or "no interference".

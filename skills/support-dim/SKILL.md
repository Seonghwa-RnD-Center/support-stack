---
name: support-dim
description: Look up pipe support catalog dimensions through the support dimension API (support-dim-api). Takes a catalog Type key (TB-M24, VH1T-0-M12, HSL M10/20), a drawing table (TB-003-R0), or a product type, and shows the dimension values with their labels, the formula and inputs behind a calculated cell, or the drawing PDF. Use when the user asks for a dimension, a size table, a catalog value, a formula of a cell, or a drawing of a support catalog item.
allowed-tools: Bash(curl:*)
---

# Support catalog dimensions

Take every value, label, formula, and drawing from the API response. Never fill in a dimension from memory or by guessing.

## API

- Base URL: `${SUPPORT_DIM_API_URL:-http://2PMAI.seonghwa.co.kr:5050}`. This is the company server, reachable only from the company network.
- To use a server you run yourself, set `SUPPORT_DIM_API_URL=http://localhost:5050`.
- Every endpoint is a GET request. Responses are JSON except the PDF.
- Encode spaces in a path as `%20` (`HSL%20M10/20`). A `/` inside a key needs no encoding.

| Request | Use |
|---|---|
| `/v1/dimensions/<key>?type=<type>` | Every current row whose key column equals `<key>`, across all tables. `type` is optional. |
| `/v1/tables/<table>?key=<key>&fields=A,B` | One table: summary, columns with formulas, rows, drawings. `key` and `fields` narrow it. |
| `/v1/tables?type=<type>&kind=product` | Table list. `status` is `current` (default), `superseded`, or `all`. |
| `/v1/types`, `/v1/types/<type>` | Product types and their tables. |
| `/v1/cells/<table>/<part_id>/<field>` | One cell: value, expression, description, the cells it reads (`inputs`), and the cells that read it (`uses`). |
| `/v1/drawings?table=<table>`, `/v1/drawings/<id>` | Drawings and their tables. |
| `/v1/drawings/<id>/pdf?annotated=true` | Drawing PDF. `annotated=true` gives the copy with index notes. |
| `/health` | Server state. `catalog` is `ready`, `loading`, or `error`. |

```bash
curl -sS "${SUPPORT_DIM_API_URL:-http://2PMAI.seonghwa.co.kr:5050}/v1/dimensions/TB-M24"
```

## Procedure

1. Read the key, table, or type from the request.
   - A catalog Type such as `TB-M24`: `/v1/dimensions/<key>`.
   - A drawing table such as `TB-003-R0`: `/v1/tables/<table>`, with `key` when the user names one row.
   - Only a product type or an item family: `/v1/types/<type>` or `/v1/tables?type=<type>` first, then the table.
2. If `/v1/dimensions` returns several rows, show every table it came from. Do not pick one silently.
3. When the user asks why a value is what it is, call `/v1/cells/<table>/<part_id>/<field>` with the `part_id` from the row.
4. When the user asks for the drawing, download the PDF into the current directory:

```bash
curl -sS -o "<id>.pdf" "${SUPPORT_DIM_API_URL:-http://2PMAI.seonghwa.co.kr:5050}/v1/drawings/<id>/pdf"
```

5. On an error, show `detail` as it is.
   - 404: the table, row, column, or drawing does not exist. Try `/v1/types` or `/v1/tables` to find the right name, and say what you searched.
   - 409: the server cannot read or calculate its DB. Report `detail` and stop.
   - A slow first answer or `catalog: loading` on `/health`: the server is still calculating (20 to 90 seconds after start). Wait and retry once.
   - Connection refused: tell the user to check that they are on the company network and that support-dim-api is running on the company server. The backend repository's `support-dim-api/README.md` explains how to run it.

## Answer format

- State the table, the key column, and the drawing number before the values.
- Show values in a table with the screen label (`labels` or `fields[].label`) next to the column name when they differ.
- Values come rounded to 10 decimals. Show them as returned, without trailing `.0`.
- For a cell, show the value, `expression`, `description`, and each input as `table part_id field = value`.

## 3D models

This skill does not build models. For a clamp 3D model or STEP file, use the `support-3d-model` skill.

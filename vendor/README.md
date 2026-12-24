# vendor: outside libraries kept as this app's own files

Nothing in this app is loaded from an outside server at run time. Each file below is the unchanged file from its
official npm package, at the version the app was tested with. Checked on 25 Dec 2026: the package was downloaded
from the npm registry, its sha512 matched the hash npm publishes and npm's registry signature verified, and the
file was copied out byte for byte.

| File | Package and version | File inside the package | Bytes | SHA-256 | Licence | Used by |
|---|---|---|---|---|---|---|
| `exceljs-4.4.0.min.js` | `exceljs@4.4.0` | `dist/exceljs.min.js` | 947,702 | `7e49da68588e250dbb8bba190d2caa8ab3787cc0284bda1d8b2f805c4df742c9` | MIT (`exceljs-LICENSE.txt`) | More → Export → Excel |
| `jspdf-2.5.1.umd.min.js` | `jspdf@2.5.1` | `dist/jspdf.umd.min.js` | 364,463 | `98ccf17aa10c20bb1301762618fcc9b6ab3a4e7f26b6071d64d0b41154df3875` | MIT (`jspdf-LICENSE.txt`) | More → Export → PDF |
| `jspdf-autotable-3.8.2.min.js` | `jspdf-autotable@3.8.2` | `dist/jspdf.plugin.autotable.min.js` | 38,976 | `27a9c3b61843c6312b87f142d40fe77c0f0f054c9f3cdeccc4bfd5f3322859c8` | MIT (`jspdf-autotable-LICENSE.txt`) | More → Export → PDF |
| `supabase-js-2.120.0.js` | `@supabase/supabase-js@2.120.0` | `dist/umd/supabase.js` | 222,811 | `41d8bb734a812c41b876a55beb410fe817b5f3910effa2c0cae5199efdd1e474` | MIT (`supabase-js-LICENSE.txt`) | meshari-auth.js (every app start) |
| `xlsx-0.18.5.full.min.js` | `xlsx@0.18.5` | `dist/xlsx.full.min.js` | 881,727 | `c9506197caf809a075b6dee1da0d36fb19da7158ffe8a88e7b0c96c5d8623c99` | Apache-2.0 (`xlsx-LICENSE.txt`) | Past years → import an Excel file |

npm's published hash of each package (the `dist.integrity` value):

- `exceljs@4.4.0`: `sha512-XctvKaEMaj1Ii9oDOqbW/6e1gXknSY4g/aLCDicOXqBE4M0nRWkUu0PTp++UPNzoFY12BNHMfs/VadKIS6llvg==`
- `jspdf@2.5.1`: `sha512-hXObxz7ZqoyhxET78+XR34Xu2qFGrJJ2I2bE5w4SM8eFaFEkW2xcGRVUss360fYelwRSid/jT078kbNvmoW0QA==`
- `jspdf-autotable@3.8.2`: `sha512-zW1ix99/mtR4MbIni7IqvrpfHmuTaICl6iv6wqjRN86Nxtwaw/QtOeDbpXqYSzHIJK9JvgtLM283sc5x+ipkJg==`
- `@supabase/supabase-js@2.120.0`: `sha512-OYTEJXaNElU3rx1lyIIsaA2kiGGN0yKDCWRhoYfL528hHyHAjiHaQw8Hulte+xRTaUkYLOCs2USyaGiL9xgRlA==`
- `xlsx@0.18.5`: `sha512-dmg3LCjBPHZnQp5/F/+nnTa+miPJxUXB6vtk42YjBBKayDNagxGEeIdWApkYPOf3Z3pm3k62Knjzp7lMeTEtFQ==`

To check a file again:

```
npm view <package>@<version> dist.integrity      # npm's published hash
npm pack <package>@<version>                     # downloads the package (npm checks that hash)
tar -xzf <package>-<version>.tgz
sha256sum package/<file inside the package> vendor/<file>   # the two must be equal
```

To change a version: replace the file from the new package the same way, give it the new version in its name,
update the name where it is loaded and this table, and test before publishing.

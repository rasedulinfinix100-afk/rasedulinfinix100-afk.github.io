# Pre-.nojekyll snapshot — 2026-12-01

Repository: rasedulinfinix100-afk/rasedulinfinix100-afk.github.io
Branch: main
Current HEAD before this change: 6783eb89a3f9904127112d122df5c211dbea6cd5

## Existing files
- README.md (blob SHA: f79200b865199281b0a9ca5ddca14dbc2ac3504f)
  Content: # rasedulinfinix100-afk.github.io
- .well-known/assetlinks.json (blob SHA: 6d3920c6ed46d529f53e01656f85fe2e2572573c)
  Content:
```json
[
  {
    "relation": [
      "delegate_permission/common.handle_all_urls"
    ],
    "target": {
      "namespace": "android_app",
      "package_name": "com.lotto.app",
      "sha256_cert_fingerprints": [
        "1D:45:72:7F:5E:4D:D3:1A:7F:F4:E6:EF:50:67:CC:ED:EC:79:08:82:EF:ED:84:D4:A9:A3:D8:83:F6:CE:31:02"
      ]
    }
  }
]
```

## Planned change
- Add an empty root-level .nojekyll file so GitHub Pages does not apply Jekyll processing to dot-directories such as .well-known.
- No application source, platform repository, or Supabase files will be modified.

# Pre-Digital Asset Links snapshot — 2026-12-01

Repository: rasedulinfinix100-afk/rasedulinfinix100-afk.github.io
Branch: main
Pre-change commit: 78bcc6336e630b95c58852808ea39d351d4ea48d

## Existing repository state
- Repository was public and GitHub Pages was enabled.
- Root contained only README.md.
- README.md blob SHA: f79200b865199281b0a9ca5ddca14dbc2ac3504f
- README.md content:

```markdown
# rasedulinfinix100-afk.github.io
```

## Target path check
- /.well-known/ did not exist before this change (GitHub Contents API returned 404).
- No existing assetlinks.json was overwritten.

## Planned addition
Create /.well-known/assetlinks.json for Android TWA association:
- namespace: android_app
- package_name: com.lotto.app
- relation: delegate_permission/common.handle_all_urls
- SHA-256 certificate fingerprint: 1D:45:72:7F:5E:4D:D3:1A:7F:F4:E6:EF:50:67:CC:ED:EC:79:08:82:EF:ED:84:D4:A9:A3:D8:83:F6:CE:31:02

No website application source, Supabase configuration, or platform repository files are changed by this snapshot or planned addition.

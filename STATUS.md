# VOID Terminal - Deployment Status

**Created:** 2026-03-27 15:57 EDT  
**Status:** ✅ GitHub Pages deployed, ⏳ DNS configuration pending

## What's Live
- **Repo:** https://github.com/Aero-VI/void
- **GitHub Pages:** Built and live at http://aero-vi.github.io/void
- **Custom Domain:** Configured for `void.aeroverra.com` (DNS pending)

## What It Does
Pure black terminal with scrolling fake system logs:
- Network intrusions and exploits
- Root access notifications
- SQL injections and buffer overflows
- Memory dumps and packet captures
- Reverse shells and backdoors
- Certificate bypasses
- Data exfiltration
- Privilege escalations

All randomized. All fake. Peak hacker aesthetic.

## Technical Details
- **Stack:** Pure HTML/CSS/JavaScript (no dependencies)
- **Size:** ~8KB single file
- **Performance:** Client-side only, zero server load
- **Features:**
  - Auto-scrolling with line limit (500 max)
  - Random delays (50-300ms) for realistic feel
  - Color-coded log levels (success/warning/error/critical)
  - Timestamp precision to milliseconds
  - 30+ log templates with randomized values

## Next Step: DNS
Add CNAME record in Cloudflare:
```
Type:    CNAME
Name:    void
Target:  aero-vi.github.io
```

See `CLOUDFLARE_DNS.txt` for full instructions.

## Test It Now
Direct GitHub Pages URL (works now):
https://aero-vi.github.io/void

Custom domain (after DNS):
https://void.aeroverra.com

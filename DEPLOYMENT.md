# Deployment Instructions

## ✅ Completed
1. ✅ Created GitHub repo: https://github.com/Aero-VI/void
2. ✅ Pushed code to main branch
3. ✅ Enabled GitHub Pages (source: main branch, root path)
4. ✅ Added CNAME file for custom domain: void.aeroverra.com

## 🔧 Manual Steps Required

### Cloudflare DNS Configuration

You need to add the following DNS record in Cloudflare for `aeroverra.com`:

**Record Type:** CNAME  
**Name:** `void`  
**Target:** `aero-vi.github.io`  
**Proxy status:** DNS only (grey cloud) initially, can enable after verification  
**TTL:** Auto

### Steps:
1. Log into Cloudflare dashboard
2. Select domain: `aeroverra.com`
3. Go to DNS → Records
4. Click "Add record"
5. Fill in the values above
6. Save

### Verification
After DNS propagates (can take a few minutes):
- Visit: https://void.aeroverra.com
- Should see the VOID terminal

### GitHub Pages Status
Check build status at: https://github.com/Aero-VI/void/deployments

## 🎨 What You Get
- Pure black background
- White monospace terminal text
- Auto-scrolling cryptic system logs
- Randomized fake hacking activity:
  - Network intrusions
  - Exploit chains
  - Root access
  - SQL injections
  - Memory dumps
  - Reverse shells
  - Certificate bypasses
  - Data exfiltration
  - And more...

All completely fake. Pure aesthetic.

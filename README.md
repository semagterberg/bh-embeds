# bh-embeds

Static HTML visuals for the Biohacking House Notion blueprint. Each file is a self-contained embed deployed via Netlify and referenced inside Notion as an /embed block.

## Structure

- breathwork/    Breathing protocols (humming NO, box breathing, CO2 tolerance)
- sleep/         Sleep architecture and temperature curves
- recovery/      HRV, cold exposure, recovery markers
- outcome-stack/ The 5-tier outcome pyramid visuals
- rooms/         Room-specific systems and equipment

## URL pattern

https://bh-embeds.netlify.app/{folder}/{filename}.html

## Workflow

1. Add or edit an HTML file in the appropriate folder
2. git add . && git commit -m "message" && git push
3. Netlify auto-deploys in 20 seconds
4. Refresh the Notion embed

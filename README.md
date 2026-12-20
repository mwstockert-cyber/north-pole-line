# North Pole Line

This is a web page where a parent enters a few details about their kid, taps **Call Santa**, and the kid talks live with an AI Santa in the phone's browser. Profiles are saved on each phone, so it can be reused every year. To share it, send the link: friends add their own kids on their own phones.

## One-time setup (~20 min)

1. **Vapi account:** sign up at vapi.ai. Under **API Keys**, copy the **Private** key and the **Public** key.
2. **Create Santa:**
   ```bash
   chmod +x create-santa.sh
   VAPI_PRIVATE_KEY=sk_... ./create-santa.sh
   ```
   This prints `Assistant ID: ...`. To change the prompt later, edit `santa-assistant.json` and run it again with the ID: `./create-santa.sh <assistant-id>`.
3. **Pick a better voice (recommended):** in the Vapi dashboard, open the assistant and go to **Voice**. The default is Vapi's "Leo," which is deep but not very Santa-like. Choose ElevenLabs as the provider and search its voice library for "Santa" or "old jolly man." Test it in the dashboard.
4. **Fill in the page:** paste the public key and assistant ID into `CONFIG` near the bottom of `index.html`. That way friends see no setup screen.
5. **Host it:** it has to be served over HTTPS for the microphone to work. Either way below is fine:
   - GitHub Pages: create a repo, push `index.html`, then go to Settings → Pages.
   - Your VPS: put the file behind nginx/Caddy with HTTPS.
6. **Lock down the public key:** in Vapi's API Keys settings, restrict the public key to your page's domain, so nobody else can run calls on your account.

## Notes
- **Cost:** calls bill to your Vapi account, including calls friends make. The usual rate is cents per minute, so a 5-minute call costs well under a dollar. Check Vapi's pricing page and set a spending limit.
- **Privacy:** kid details stay in each phone's browser storage. They're sent to Vapi and the AI model only during a call. Recording is off by default (`artifactPlan.recordingEnabled` in the JSON). If you want a keepsake, record from a second device.
- **Model:** the default is `gpt-4.1-mini`, which is fast and cheap. You can change it in the JSON.
- **Testing:** use **Practice** before the real call. Try saying "Can I have a pony?" to confirm Santa doesn't promise gifts.

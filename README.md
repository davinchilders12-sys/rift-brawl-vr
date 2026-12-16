RIFT BRAWL VR — FIRST WEBXR ARENA
Target: Meta Quest 3 / Quest 3S browser
This is an early browser prototype, not the full standalone APK.

WHAT'S INCLUDED
- WebXR immersive VR entry button
- Small sci-fi arena
- Two tracked controller hand markers
- Swing-to-punch training bot damage
- Trigger/select action fires a Rift Bolt
- Bot health and automatic recharge

IMPORTANT
WebXR requires a secure HTTPS website (or localhost). Opening index.html directly as a file
will generally not allow immersive VR. The page also imports Three.js from jsDelivr, so internet
access is required.

EASIEST PATH WITH A CHROMEBOOK
1. Create/sign in to a PlayCanvas account at https://playcanvas.com/
2. Create a blank project.
3. Open the project and use its Code Editor / asset upload workflow to add index.html, or use
   PlayCanvas hosting for a project website if available in your account.
4. If PlayCanvas' project editor does not serve a plain custom HTML entry point, use GitHub Pages:
   - Create a new public repository.
   - Upload index.html.
   - In repository Settings > Pages, deploy from the main branch / root.
   - Wait for the HTTPS Pages URL.
5. Open that HTTPS URL in Meta Quest Browser.
6. Tap START ARENA, then Enter VR.

QUEST CONTROLS
- Swing either controller quickly through the bot to punch.
- Squeeze the trigger (select action) to fire an energy bolt.
- Move your head/body naturally within your Guardian boundary.

NOTES / LIMITS
- This is a first prototype, not multiplayer.
- Hand markers are simple spheres, not finished hand models.
- The bot is a training target, not a full opponent AI.
- Performance and WebXR input behavior should be tested on the headset.
- Use a clear play area and a comfortable Guardian boundary.

ESHA KHATTAK & ASHIR SIDDIQUI
Wedding invitation — one page, no build step.

────────────────────────────────────────────────────────────────────
WHAT IS IN HERE
────────────────────────────────────────────────────────────────────
index.html            the whole invitation (HTML + CSS + JS in one file)
vercel.json           tells Vercel to cache the films and images
media/mayon.mp4       the Mayon film      (11.8s, loops)
media/nikkah.mp4      the Nikkah film     (6.7s, loops)
media/shalima.mp4     the Shalima film    (8.1s, loops)
media/bg-*.jpg        a blurred still per film, fills the frame behind it
media/og.jpg          the picture WhatsApp shows when you share the link
media/icon.png        the little wax-seal icon in the browser tab

Total: about 6 MB. The photographs and all the artwork are already
inside index.html, so there is nothing else to upload.

════════════════════════════════════════════════════════════════════
READ THIS FIRST: THE WHATSAPP PREVIEW
════════════════════════════════════════════════════════════════════
When you send the link on WhatsApp it shows a card: the sealed cream
envelope with both names and the dates. For that card to appear, two
lines in index.html must hold the REAL address of your deployed site.
They are right at the top, inside a box of comments, and they
currently read:

    <meta property="og:url"   content="https://ashir-weeding-card.vercel.app/">
    <meta property="og:image" content="https://ashir-weeding-card.vercel.app/media/og.jpg">

Deploy once, look at the address Vercel gives you, and if it is not
that one, put yours in both lines and deploy again. Keep the
"/media/og.jpg" on the end of the second line.

WhatsApp remembers a link's preview for a while. If you shared the
link before fixing this, add "?2" to the end of the link the next
time you send it, so WhatsApp fetches the card afresh.

To check the card without sending it to anyone:
    https://developers.facebook.com/tools/debug/   (paste your link)

────────────────────────────────────────────────────────────────────
WHAT IT DOES
────────────────────────────────────────────────────────────────────
Tap the wax seal      the envelope opens and the sound turns on
Scroll / swipe        moves through the whole invitation
The four drums        Dha, Dhin, Na, Tin — tap any one and it plays
                      (on a keyboard: A, S, D, F)
Auto beat             plays the theka on its own
Tali bajao            a round of claps
Speaker, top right    turns all sound off and on
Get directions        opens that venue in Google Maps
Add to calendar       adds that function to Google Calendar,
                      with its real date, time, venue and note
Confirm on WhatsApp   opens WhatsApp with the RSVP already written
Send my duas          opens WhatsApp with the duas already written

THE FUNCTIONS
  Mayon      Thu 31 December 2026 · 8:00 PM · Khattak House, Multan
  Nikkah     Fri 1 January 2027 · 7:00 PM · Luckhwera House, Multan
  Mehendi    Fri 1 January 2027 · 8:00 PM · Luckhwera House, Multan
  Shalima    Sat 2 January 2027 · 8:00 PM · Grand Venue Marquee, Multan

Mayon, Nikkah and Shalima each play their own film behind the
details. The films are muted, load only when their section is near,
and play only while it is on screen.

────────────────────────────────────────────────────────────────────
THE OTHER THING TO FINISH: THE WHATSAPP NUMBER
────────────────────────────────────────────────────────────────────
Right now the two WhatsApp buttons open WhatsApp with the message
written but ask the guest to pick who to send it to. To send it
straight to you, open index.html, find this line:

    whatsapp : "",

and put your number in it — digits only, country code first, no +
and no spaces. For example:

    whatsapp : "923001234567",

────────────────────────────────────────────────────────────────────
PUT IT ON VERCEL
────────────────────────────────────────────────────────────────────
Easiest way (no command line):
  1. Go to vercel.com and sign in.
  2. "Add New…" → "Project" → "Deploy" tab → drag this whole folder in.
     (Drag the FOLDER, not just index.html — media must go too.)
  3. Framework preset: "Other". No build command. Output directory: ./
  4. Deploy. The link it gives you is the invitation.

With the command line instead:
     npm i -g vercel
     cd esha-ashir-wedding-invite
     vercel --prod

Through GitHub:
     push this folder to a repository, then import it on Vercel.
     Again: framework "Other", no build command.

Any other static host works the same way (Netlify, Cloudflare Pages,
GitHub Pages) — it is a plain folder of files.

────────────────────────────────────────────────────────────────────
CHANGING THE DETAILS
────────────────────────────────────────────────────────────────────
Near the top of the script in index.html there is one block that
holds everything — names, every function's day, date, time, venue,
address, note and dress colours, the RSVP deadline and the WhatsApp
number. Search for:

    const INVITE = {

Change the text there and the whole page follows: the headings, the
countdown, the Google Maps links and the calendar entries are all
built from it.

────────────────────────────────────────────────────────────────────
NOTES
────────────────────────────────────────────────────────────────────
· Sound can only start after someone taps the seal — every phone
  browser requires a tap first. That is normal.
· The dholki is synthesised in the browser, not an audio file, so
  there is nothing extra to load.
· On a laptop the invitation sits in a phone-shaped column in the
  middle of the screen. That is on purpose.
· Fonts come from Google Fonts, so the page needs an internet
  connection to look exactly right.

Build a landing page for Office Massage Malta, an on-site chair massage company for workplaces in Malta. The page already exists and is approved. It is in my GitHub repo `ignacionavarrorios/office-massage-malta-lp`.

Read `index.html` in that repo first. It holds all the HTML, CSS and JavaScript. Then rebuild the page in React + Tailwind so it looks and works the same on phone and desktop. Copy every image from `public/images` and keep the same file names.

Do not rewrite, shorten or add any text. Do not add sections, stock photos, AI photos, countdowns or extra reviews.

**Design**
- Font: Jost (400, 500, 600, 700).
- Colors: teal #5FB2AC, dark teal #115F59 for buttons and accents, charcoal #212529 for headings, light tint #EEF7F6.
- Mobile first. Check it at 375px and 1280px wide.

**Section order**
1. Sticky header, then the hero with photo, headline and form. Keep "For HR and office managers in Malta", the headline "On-site chair massage that shows your team they're appreciated" and the line "Fully clothed · No oils or creams" visible in the hero.
2. Client logos as a marquee.
3. You pick the date. We run the day.
4. How many people would you like to include?
5. Regular visits
6. Reviews
7. Rudolf, the founder
8. FAQ
9. Final call to action and footer

**Keep these behaviors**
- The form has 5 steps, one at a time, with a progress bar and a back button. The first three are tap answers that move forward on their own. Keep the same options, required fields and error messages.
- The form header shows Rudolf's photo, "Rudolf Meszesi", "Founder and massage therapist" and "20+ years' experience".
- On submit, POST the answers as JSON to `WEBHOOK_URL` with the same field names as the repo, plus the utm values and fbclid from the URL.
- Show the thank-you message only if the webhook answers OK. If it fails or the URL is empty, show "One last step" with the WhatsApp button and the message already written with the visitor's answers.
- If `BOOKING_URL` is set, show that calendar right after the thank-you, with name, email and phone filled in.
- Send the Meta `Lead` event only when the webhook answered OK.
- The Meta pixel loads only after the visitor taps Accept in the cookie bar. The bar appears on the first scroll or form tap. Keep "Cookie settings" in the footer.
- The logo marquee loops with no gap, pauses on hover and stands still for people who turned on reduced motion.
- On phones, the sticky button at the bottom hides while the form or another button is on screen.

**Settings**
Keep these three values together in one config file:
- `WEBHOOK_URL`: empty for now, I will add it.
- `BOOKING_URL`: empty for now, I will add it.
- `PIXEL_ID`: 1038015688747235

When you finish, compare your version with the repo section by section and fix anything that differs. Do not publish it yet.

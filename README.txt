Wedding RSVP site update

This package includes the wedding website pages and shared styling.

Changes:
- FormSubmit's _next redirect points to https://reuben-angelica.com/confirmation.html.
- White fixed masks cover the areas outside the frame on all four sides.
- The frame uses matching safe-area offsets so the background image stays visually inside it.

IMPORTANT:
Before uploading rsvp.html, make sure the form action still contains your actual verified FormSubmit recipient email:
<form action="https://formsubmit.co/YOUR_EMAIL_ADDRESS" method="POST">
The source package may contain EMAIL_ADDRESS as a placeholder. If your current live site already has the correct recipient email configured, keep that exact recipient address in the updated rsvp.html. Do not leave EMAIL_ADDRESS literally in the action URL.

For FormSubmit to redirect, the _next value must be the full public URL above, and confirmation.html must be published at the root of the same domain.

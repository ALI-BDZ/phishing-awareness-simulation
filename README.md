# Phishing Awareness Simulation Templates

HTML templates from a classroom phishing awareness exercise. They use a fictional company, Northwind Motors, to show how an offer email and a landing page are built and which red flags defenders should teach users to spot.

## Files

```text
phishing-simulation/
  email-template.html   Offer email with GoPhish-style {{.FirstName}} and {{.URL}} placeholders
  landing-page.html     Static fictional benefits page with no forms, scripts or data collection
  report.html           Write-up: design, red flags, safe simulation guidance and what was changed
```

Open the HTML files directly in a browser to preview them. The email uses `{{.URL}}` so a GoPhish campaign can substitute a tracked link during an authorized internal exercise.

## What this demonstrates

- An offer email that combines authority, a 48-hour deadline, a first-name greeting, a testimonial and brand styling.
- A matching landing page that would normally ask an employee to verify details.
- The red flags a user should check: sender domain, real link destination, unexpected urgency and requests for personal data.

The landing page has no input fields and sends no network requests. The email template does not contain a real logo, real address or tracking pixel.

## Safe use

These files are for security awareness training and approved simulations. Use them only with permission from the organization running the exercise and only against its own consenting staff. Do not collect passwords, do not reuse a real brand without authorization, and follow the exercise with a debrief that explains the red flags.

## Sanitization

An earlier version of this repository used a real car brand and a form that asked for an employee ID and corporate email. I replaced the brand with the fictional Northwind Motors, removed the form and rewrote the report so it describes only the templates that exist in the repository. Claims about target lists, SMTP setup, live campaign delivery and payloads were removed.

## License

MIT. See `LICENSE`.

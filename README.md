# saint-aesthetics-app-
Custom appointment booking and client charting app for Saint Aesthetics MedSpa.
Includes online booking, treatment notes, before/after photo storage, and client intake forms.
Built with Next.js, Supabase (Auth/Postgres/Storage), and Cal.com (booking).
 Features
	•	Online booking via Cal.com embed (/book)
	•	Client CRM: profiles, contact, DOB, notes (/clients)
	•	Charting for services (Botox, Brows, PMU, etc.) with machine settings, pigments, units, lots (/sessions/[id])
	•	Before/after photos: upload to Supabase Storage, thumbnail gallery, full-view
	•	Consent / intake forms: in-app forms or Jotform/Google Forms embed + webhooks
	•	Auth: Supabase email/magic link (owner + future staff roles)
	•	PWA: install on iOS/Android like an app
	•	Role-based access: owner-only dashboards; clients never see other clients

Tech Stack
	•	Frontend: Next.js (App Router), React, TypeScript
	•	Backend-as-a-Service: Supabase (Auth, Postgres, Storage, RLS)
	•	Booking: Cal.com embedded widget
	•	Email/SMS (optional): Resend/Twilio
	•	Payments (optional): Stripe Checkout
	•	Deploy: Vercel (free tier)


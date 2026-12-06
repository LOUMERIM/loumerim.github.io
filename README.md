### Lou Merim: Notes from the Verification Desk

*Standfirst: most of my working day goes into identity checks for onboarding flows. These are my plain notes on what holds up and what doesn't.*

**The daily routine**

I use FaceOnLive to take a selfie and an ID document, read and check the document, then match the face to the portrait on it. Passports, national IDs, driver licences and residence permits all go through the same flow. I call it through the API on the web side and the SDK in mobile apps.

**What I like**

The liveness check rejects a photo of a photo and a screen replay. AML, PEP and sanctions screening sits inside the same onboarding step, so I don't have to stitch two vendors together.

**Where it struggles**

Very old documents. Glare. Cropped document photos. Poor lighting. Identical twins. None of this surprises me anymore, so I keep manual review in the loop and design for it from the start.

**Sidebar: what I work on**

Onboarding for fintech, crypto, marketplaces and gaming, with some telecom and HR work on the side.

**Where to look**

FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=LOUMERIM)
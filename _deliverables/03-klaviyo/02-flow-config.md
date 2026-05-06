# Klaviyo Flow & List Configuration

## 1. Create the list

Klaviyo → Audience → Lists & Segments → Create List

- **List name:** `B2B Leads`
- **List type:** Standard
- **Enable double opt-in:** OFF (B2B inquiries should not require email confirmation — kills lead flow)

After creation, copy the List ID from the URL (looks like `Xy7zKp`) — you may need it for advanced flow steps.

## 2. Create the flow

Klaviyo → Flows → Create Flow → Create from Scratch

- **Flow name:** `B2B Quote — Inquiry Routing`
- **Trigger:** Metric → `Submitted B2B Quote` (this metric will appear after the first test form submission — see step 4)

### Flow steps (in order)

1. **Update Profile Properties** action
   - Source: trigger event properties
   - Map: `Form Source`, `Company`, `Project Type`, `Primary Interest`, `Project Volume`, `Project Details`

2. **Add to List** action → list `B2B Leads`

3. **Send Email** (optional — confirm with client first)
   - To: profile email
   - Template: short acknowledgment ("Thanks — our commercial team will reach out within 1 business day.")

4. **Send Email** (internal notification — confirm with client first)
   - To: `sales@eliterecoverywellness.com`
   - Subject: `New B2B Quote — {{ event.Form Source | upcase }} — {{ profile.Company }}`
   - Body: include all event properties (use `{{ event.* }}` merge tags)

## 3. Activate the flow

After all 4 steps test, set status to **Live**. Until you're ready to receive real submissions, leave as **Draft** and use Manual Trigger for testing.

## 4. First-test gotcha

The `Submitted B2B Quote` metric does NOT exist in Klaviyo until at least one event is fired. Steps:

1. Submit a test entry on `/pages/commercial` form (live or draft theme).
2. Wait 1–2 minutes.
3. Refresh Klaviyo → Analytics → Metrics → search "Submitted B2B Quote".
4. Once the metric appears, go back to your flow and set the trigger to it.
5. Re-test.

## 5. Acceptance criteria — verify each

- [ ] Test profile appears in Klaviyo Profiles within 2 minutes of submission
- [ ] Profile is added to **B2B Leads** list
- [ ] Profile has `Form Source` custom property matching the page (`commercial`/`gyms`/`clinics`/`homebuilders`)
- [ ] Profile has `Company`, `Project Type`, `Primary Interest`, `Project Details` properties populated
- [ ] `Submitted B2B Quote` event appears on the profile timeline
- [ ] (If enabled) Internal notification email reaches `sales@eliterecoverywellness.com`
- [ ] Form on the page shows the inline success message (no broken state)

## 6. Test emails to use

Use 4 different test emails so each form submission creates a distinct profile:

| Form | Test email |
|------|------------|
| Commercial | `test+commercial@<your-test-domain>` |
| Gyms | `test+gyms@<your-test-domain>` |
| Clinics | `test+clinics@<your-test-domain>` |
| Homebuilders | `test+homebuilders@<your-test-domain>` |

After acceptance, delete or merge these test profiles so the production list stays clean.

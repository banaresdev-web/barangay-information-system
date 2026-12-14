# Barangay Information System - Figma Prototype

## Group Members
- Banares, Mark Anthony
- Beltran, Jackie
- Delfin, Patrick
- Geronimo, Tannia
- Hapal, Joshua

**Course & Section:** BSIT-3B

## Prototype Link
- Design file (view and edit): https://www.figma.com/design/AX6YLCDQNUamY4SHb3MuNg
- Prototype (click-through only): https://www.figma.com/proto/AX6YLCDQNUamY4SHb3MuNg

## Overview
This prototype has two separate sides:
1. **Resident (User) Side:** For residents to sign up, request clearances, track requests, and manage their own profile.
2. **Admin (Staff) Side:** For barangay officials to sign in, review requests, manage residents and records, and view reports.

## How to Open and Run the Prototype
1. Open the prototype link above and click **Present** (the play button in the top-right corner).
2. **To test the resident side:** Start at **Resident Login** and click **Log In**. Or click **Don't have an account? Sign up**, fill in the form, and click **Submit Registration** to see the pending verification screen.
3. **To test the admin side:** Start at **Staff Sign In** (reach it from the resident login screen) and click **Sign In**.
4. Use the sidebar to move between screens. The **Log out** button returns to the matching login screen. Click the profile card to open **My Account** (admin) or **My Profile** (resident).

**Note:** All names, IDs, records, and figures are fictional sample data. No real residents or barangay records are included. The prototype does not save data, and login and approvals are simulated.

## Screens

### Resident (User) Side
| Screen | Purpose |
|--------|---------|
| Resident Login | Resident sign in |
| Resident Sign Up | New resident registration |
| Account Pending | Shown after registration; waiting for staff verification |
| Resident Dashboard | Welcome message, summary cards, and "My Requests" table |
| New Clearance Request | Clearance request form |
| Request Submitted | Confirmation with reference number |
| Request Status | Step-by-step tracker (submitted, verified, approved, ready for release) |
| My Profile | Edit personal details and password |

### Admin (Staff) Side
| Screen | Purpose |
|--------|---------|
| Staff Sign In | Staff sign in |
| Admin Dashboard | Summary cards, recent requests, and "Review Requests" button |
| Clearance Requests Queue | List of requests with status tabs and Review buttons |
| Residents Registry | Resident records and search |
| Add Resident | Form to add a resident record |
| Certificates | Certificate types and issued certificates |
| Blotter Records | Incident cases with status |
| Reports | Summary cards and monthly chart |
| My Account | Edit admin profile details and password |

## Requirements Checklist

Replace the placeholder text in the "Functional Requirement" column with the exact wording from our proposal.

| No. | Functional Requirement (from proposal) | Screen / Section in Prototype | Status |
|-----|----------------------------------------|-------------------------------|--------|
| FR-1 | [Requirement from proposal] | Resident Sign Up and Account Pending | Done (simulated) |
| FR-2 | [Requirement from proposal] | Resident Login and Staff Sign In | Built (simulated; not yet visually verified) |
| FR-3 | [Requirement from proposal] | Resident Dashboard (summary and My Requests) | Done |
| FR-4 | [Requirement from proposal] | New Clearance Request form and Request Submitted | Done |
| FR-5 | [Requirement from proposal] | Request Status (workflow tracker) | Done (simulated) |
| FR-6 | [Requirement from proposal] | My Profile (resident) and My Account (admin) | Done (simulated) |
| FR-7 | [Requirement from proposal] | Clearance Requests Queue (admin) | Built (Review buttons not linked yet) |
| FR-8 | [Requirement from proposal] | Residents Registry and Add Resident | Partial (resident approve/reject step not built yet) |
| FR-9 | [Requirement from proposal] | Certificates | Done (issue button not linked) |
| FR-10 | [Requirement from proposal] | Blotter Records | Done (new entry not linked) |
| FR-11 | [Requirement from proposal] | Reports | Done |
| FR-12 | [Requirement from proposal] | Staff access management (User Accounts, role assignment) | Pending |

## Pending Tasks
- Connect the **Review** buttons in the Clearance Requests Queue to a request review screen.
- Add an approve and reject step for new resident sign-ups on the Residents screen.
- Add a request review step on the resident side, so residents can see when staff act on their request.
- Build the staff access management screens (User Accounts, Edit Role dialog, and Access Not Granted message).
- Remove the "Barangay staff? Sign in here" link from the Resident Login screen, if it's still there.
- Change the admin sidebar card's top line from "User Acount" to "Admin User," if it's still there.
- Visually check the new resident screens, Staff Sign In, and the Clearance Requests Queue.

## Notes and Known Limitations
- Approval, rejection, and staff access assignment are simulated. No backend, database, or real login is included.
- Residents can only sign up as residents. Staff access is planned to be granted by an admin, not chosen during sign-up.
- Forms and buttons show the layout only. Saving, editing, and deleting do not change any data.
- Certificates, Blotter, and Reports show sample figures only.

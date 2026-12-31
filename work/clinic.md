[← Aditya Tadge](../README.md)

# Vishwanath Neuro & ENT Care

**In production** · TypeScript · React · FastAPI · PostgreSQL

I designed the system around a patient visit. Online bookings and walk-ins meet at reception, then move through a doctor’s queue, optional lab or pharmacy work, and checkout. The clinic uses it across two specialties.

## What happens to a visit after someone books?

The clinic has a neurologist and an ENT specialist. A person booking from a phone and a person arriving at the counter need to reach the right doctor. From there, their visits can take very different paths.

### One visit across five staff roles

<picture><source media="(prefers-reduced-motion: reduce)" srcset="../media/clinic.svg"><img src="../media/clinic.gif" alt="Bookings and walk-ins enter one reception queue. The doctor can order tests or medicines. Reception handles billing." width="100%"></picture>

[Still diagram](../media/clinic.svg) · [Open the animation](../media/clinic.gif)

### Two ways in

Patients can book in one of three languages without creating an account. Reception can register a walk-in directly. I kept the two entry points separate and brought them together at the doctor’s queue. Staff can work from one view of arrivals.

### A workspace for each role

I mapped the work of reception, doctors, the lab, pharmacy and administrators before defining the screens. Doctors record findings, prescriptions and test requests. Lab and pharmacy staff handle their own orders. Administrators oversee the operation. A consultation can finish without either downstream service.

![The image shows the public appointment form before a patient enters any details.](../media/clinic-booking.webp)

The image shows the public appointment form before a patient enters any details.

### Where access decisions happen

I kept permission checks in the API. That gives staff a consistent set of rules when they move between booking, queues and billing.

### When a test is still pending

A pending result matters to reception, but a patient may need to leave before the result arrives. The checkout flow warns staff about an outstanding test and lets them continue. A regression test covers that choice and a second checks that the warning stays out of the way when nothing is pending.

## Public links

[Clinic website](https://vishwanathneurocare.in/) · [OpenVAV](https://openvav.vercel.app/)

---

[Back to selected work](../README.md#selected-work) · [Portfolio](https://adityatadge31.github.io/)

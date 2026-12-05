# Sistema Educativo · School management

> Fees and collections, grades and report cards, attendance, notices to
> families, portals for parents and students, and the school's own website, in
> a single system. Built for Venezuela and ready for any Spanish-speaking
> country.

**Status:** live, with a public demo for 8 roles ·
**Proprietary system** by Kusarive Solutions LLC ·
[Versión en español](README.md) ·
[Presentation page](https://rjblancos.github.io/sistemaedu-showcase/) ·
**[Try the live demo](https://demo.tusistemaedu.com)** ·
**[Download the PDF presentation](presentacion/Sistema-Educativo-presentacion.pdf)** (in Spanish)

---

![Principal's dashboard](capturas/direccion-panel.jpg)

*The principal sees the whole school on one screen: students, teachers,
parents, staff, and income and expenses for the month and the year. Sample
school from the public demo; the interface is in Spanish.*

## What it solves

In many schools information is scattered: late payers in a spreadsheet, grades
in the teacher's notebook, the student list in another file and payment
receipts on somebody's phone. The same happens with families: chat groups per
section, private messages, printed notices that come back crumpled and phone
calls just to ask whether there is school tomorrow. Staff lose hours confirming
payments and building report cards by hand.

Sistema Educativo brings administration, academics and family communication
together. What is entered once is seen by everyone who needs it, and everyone
signs in with their own account and sees only what concerns them.

## What it does

- **Fees and collections.** Enrollment and monthly fees for the year with due
  dates, in dollars or bolívars. Parents see what they owe and pay online
  (mobile payment or digital dollars, through PagosBI) or report their
  transfer, and the office approves it. Discounts, waivers and late fees per
  student, and overdue reports by grade and section.
- **Grades, report cards and transcripts.** Exams per term, grade entry per
  subject, grade sheets, report cards, honor roll and transcripts. Management decides when
  each term is published. Promotion to
  the next year keeps the full history.
- **Attendance in minutes.** Daily and per subject, from a computer or phone,
  with leave requests and monthly reports per student, section and subject.
  Staff attendance too.
- **Official communication.** Notice board targeted by role, events and
  academic calendar, bulk email and SMS with a delivery log, and in-app chat
  with families with no personal phone numbers.
- **Portals for every family.** Parents sign in from their phone's browser,
  with nothing to download, and see fees, grades, attendance, timetable,
  homework and notices for each of their children with a single account.
  Students have their own portal with timetable, grades, homework and online
  exams.
- **Timetables, homework and planning.** Timetables per section and per
  teacher, homework with due dates, lesson plans and downloadable study
  material.
- **Front desk and behavior.** Admission inquiries with follow-up, visitor
  log, complaints, phone calls and mail; behavior incidents with positive and
  negative points.
- **Staff, payroll and accounting.** Staff directory, roles, attendance and
  leave, payroll with batch printing, teacher evaluation, income, expenses,
  bank accounts and profit-and-loss statement.
- **Library, transport, boarding and inventory.** Books, members and loans;
  routes, vehicles and assigned students; rooms for boarding schools; items,
  suppliers, purchases and deliveries.
- **The school's website, included.** Each school gets its own address with
  home, news, gallery, events and contact pages, updated by staff from the
  dashboard.

## Screenshots

| Principal | Transcript |
|---|---|
| ![Principal](capturas/direccion-panel.jpg) | ![Transcript](capturas/direccion-certificado.jpg) |

| Grade sheet | Daily attendance |
|---|---|
| ![Grade sheet](capturas/direccion-sabana.jpg) | ![Daily attendance](capturas/direccion-asistencia.jpg) |

| Report card | Academic calendar |
|---|---|
| ![Report card](capturas/direccion-boletin.jpg) | ![Academic calendar](capturas/direccion-calendario.jpg) |

| Income and expenses (accountant) | Fee invoices |
|---|---|
| ![Income and expenses (accountant)](capturas/contador-panel.jpg) | ![Fee invoices](capturas/contador-cuotas.jpg) |

| Class timetable | Online exams |
|---|---|
| ![Class timetable](capturas/alumno-horario.jpg) | ![Online exams](capturas/alumno-examen.jpg) |

| Borrowed books | Transport per student |
|---|---|
| ![Borrowed books](capturas/biblioteca-prestamos.jpg) | ![Transport per student](capturas/transporte-reporte.jpg) |

| Admission inquiries | The school's website |
|---|---|
| ![Admission inquiries](capturas/recepcion-admisiones.jpg) | ![The school's website](capturas/web-colegio.jpg) |

**On the parent's and student's phone:**

<p>
<img src="capturas/movil/representante-panel.jpg" alt="Parent dashboard" width="190">
<img src="capturas/movil/alumno-panel.jpg" alt="Student dashboard" width="190">
<img src="capturas/movil/alumno-horario.jpg" alt="Student timetable" width="190">
<img src="capturas/movil/representante-notas.jpg" alt="Term grades" width="190">
</p>

Screenshots of the sample school in the public demo, with made-up data. The
interface is in Spanish.

## Roles

Every role can be tried in the public demo in one click, with no sign-up.

| Role | What it does | Demo |
|---|---|---|
| Principal | School overview, collections, reports, users and permissions. | [Enter](https://demo.tusistemaedu.com/login?rol=admin) |
| Teacher | Attendance, grades, homework, lesson plans and their timetable. | [Enter](https://demo.tusistemaedu.com/login?rol=docente) |
| Parent | Fees, grades, attendance and notices for each child. | [Enter](https://demo.tusistemaedu.com/login?rol=representante) |
| Student | Timetable, grades, homework and online exams. | [Enter](https://demo.tusistemaedu.com/login?rol=estudiante) |
| Accountant | Payments awaiting approval, income, expenses and collection reports. | [Enter](https://demo.tusistemaedu.com/login?rol=contador) |
| Front desk | Admissions, visitors, complaints, calls and mail. | [Enter](https://demo.tusistemaedu.com/login?rol=recepcionista) |
| Library | Books, members and loans. | [Enter](https://demo.tusistemaedu.com/login?rol=bibliotecario) |
| Transport | Routes, vehicles and assigned students. | [Enter](https://demo.tusistemaedu.com/login?rol=conductor) |

## Technical guarantees

| Area | What the system guarantees |
|---|---|
| **Isolated data** | Each school has its own space: no other school on the platform can see its data. |
| **Users and permissions** | Everyone has their own account and sees only what their role allows. |
| **Encrypted connection** | The whole system runs over a secure connection, from computer or phone. |
| **Automatic backups** | Data is backed up automatically to a separate server. |
| **History kept** | When the school year rolls over, past grades and records remain available. |
| **Nothing to install** | Runs in the browser; the Kusarive team handles every update. |

## Built with

| Language | Where |
|---|---|
| **PHP** | Logic: collections, grades, attendance, permissions and isolation between schools |
| **JavaScript** | Interactive screens, calendar and charts |
| **SQL** | Multi-school storage |

GitHub's language bar only measures the files in this repository, which is
documentation.

## In numbers

- **8 roles**, each with its own dashboard.
- **3 terms** per school year, with report card and transcript.
- **1 own web address** for every school.
- **0 programs** to install.

## Want to see it running at your school?

Open the public demo right now, no sign-up, or write to us: we'll prepare a
proposal based on your number of students and what you need to sort out first.
Onboarding includes loading your data and training your team.

- Demo: [demo.tusistemaedu.com](https://demo.tusistemaedu.com)
- Web: [tusistemaedu.com](https://tusistemaedu.com)
- Email: [info@tusistemaedu.com](mailto:info@tusistemaedu.com)
- Presentation: [PDF, in Spanish](presentacion/Sistema-Educativo-presentacion.pdf)

## What's new

- **Dec 5, 2026** · Term grade the Venezuelan way: average out of 20, a letter from each school's own scale and how many subjects were failed. Students, parents and the student record all show it.
- **Dec 5, 2026** · Grades are published by date: students and parents see each term once management publishes it. Parents see their child's attendance by month, with totals.
- **Dec 5, 2026** · Showcase published, with a PDF presentation and direct access to the demo for each role.

Full log: [CHANGELOG.md](CHANGELOG.md).

© 2026 Kusarive Solutions LLC. See [LICENSE](LICENSE).

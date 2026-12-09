# Vercel X: respuestas enviadas

Fuente: `vercel_x_answers_en.pdf`, el documento del que Pastor copió las respuestas al formulario ([vercel.com/x/apply](https://vercel.com/x/apply), cierre 29 nov 2026, 11:59 PM PT). Vercel no deja ver la aplicación ya enviada, así que esto es lo que **se preparó para pegar**, no una captura del formulario. Las respuestas se ajustaron al video final ([`video-script.md`](video-script.md)).

Se omiten el correo y los datos de contacto personales: el repo es público mientras esperamos respuesta.

## 1. Contacto

| Campo | Respuesta |
| --- | --- |
| Nombre | Pastor Jimenez (aplicante) |
| Company name | Tridi |
| X profile | `https://x.com/YOUR_HANDLE` en el borrador: `TODO(pastor)` qué se puso de verdad |
| GitHub | https://github.com/Torpass |
| Other profile | https://tripealo.app |

## 2. Ubicación

| Campo | Respuesta |
| --- | --- |
| City / Country | Barquisimeto, Venezuela |
| Willing to stay in SF for the full program? | Yes |

## 3. Proyecto

**What are you building?** (429/500)

> Tridi is a Physical AI engine that runs in the browser using MuJoCo and reinforcement learning. It turns ordinary human video into control policies for humanoid robots like the Unitree G1 and H1. The same engine also simulates physical robots from CAD and code to train small neural networks compiled to C, and uses multimodal AI to turn factory P&ID blueprints into ISA engineering docs, 3D simulations, and PLC code in seconds.

**Website:** https://trytridi.com

**What problem are you aiming to solve, and who is it for?** (458/500)

> Robotics teams and industrial integrators lack fast simulation-to-reality pipelines. Humanoid teams spend months on mocap and teleop because raw video ignores gravity, balance, and contact, while testing code on real hardware breaks machines. Meanwhile, factory automation integrators spend weeks turning plant P&ID blueprints into ISA specs, 3D simulations, and PLC code manually. Tridi gives both physics-verified control and engineering output in seconds.

## 4. Equipo

| Campo | Respuesta |
| --- | --- |
| Working on this full-time? | "Yes / No (select your current status)" en el borrador: `TODO(pastor)` qué se marcó |
| Anyone besides you participating? | Yes |
| Participant 2 | Juan Villa (https://github.com/juanevillam) |
| Participant 3 | Jose Alejandro Hernandez Torres (LinkedIn `alehernandezt`) |
| All participants in SF in person? | Yes |

César no aparece como participante: no iba a viajar.

**Why are you and your team uniquely positioned to solve this problem?** (469/500)

> We have built products together across hackathons and startups. Pastor built the agentic AI stack at the top Odoo partner in Venezuela, cutting dev cost by 73 percent in two months, and cofounded Tripealo. Juan built Crol ERP Movil from scratch for Mexico and cofounded Salvalo. Ale ran vendor events at 12 and founded my-commerce. Cesar digitized his family stores and built an earthquake aid tracker. In four weeks we took Tridi from a hackathon MVP to real hardware.

**One-minute video:** `https://youtu.be/UNLISTED_VIDEO_LINK` en el borrador (subir `tridi-vercel-x-intro-subtitled.mp4` como no listado). `TODO(pastor)`: el enlace real.

## 5. Financiamiento

| Campo | Respuesta |
| --- | --- |
| Stage | Prototype |
| Demo / repo | https://tridi-alpha.vercel.app (el código enlazado es `github.com/juanevillam/tridi`) |
| Raised venture or angel funding? | No |
| Raised for a previous company? | No |
| Accelerator that took equity? | No |

**What do you plan to validate by Demo Day?** (417/500)

> By Demo Day on March 2, we plan to validate two things. First, we want to convert our first Rockwell industrial design partner and at least two more automation integrators into paid pilots using Tridi on real factory P&ID blueprints. Second, we want to run our video-trained neural policies on real humanoid hardware like the Unitree G1 with robotics labs in the Bay Area, proving full simulation-to-reality transfer.

## 6. Preguntas finales

**Why do you want to join Vercel X?** (483/500)

> We started Tridi to explore the frontier of Physical AI and hit its real bottlenecks firsthand. Building frontier tech from Venezuela, in the middle of a complex humanitarian crisis and severe resource limits, forced us to stay grounded and ship with whatever we had. Now we want to think as ambitiously and globally as possible. Vercel X puts us in San Francisco around world-class builders and real hardware so we can pressure-test our assumptions and build a truly global company.

**Is your project currently built on Vercel?** Yes

**Anything else?** (480/500)

> Tridi has four equal cofounders: Pastor, Juan, Ale, and Cesar. Pastor, Juan, and Ale will attend San Francisco in person while Cesar supports remotely. In four weeks since Platanus Hack in Caracas, we shipped live 3D demos at trytridi.com, humanoid balance and imitation policies in the browser, our first physical robot transfer compiled to 461 bytes of C running over two minutes with zero crashes on an Arduino, and a live P&ID to PLC pipeline with a 30-year Rockwell engineer.

**How did you hear about Vercel X?** "X/social (or select the option that applies)" en el borrador: `TODO(pastor)` qué se marcó.

## Revisión contra lo que sabemos (9 dic 2026)

- **"four equal cofounders… Cesar supports remotely"**: era cierto al enviar. César ya no es fundador (ver [`../README.md`](../README.md)). Si Vercel pregunta, la respuesta honesta es que el equipo quedó en tres: Pastor, Juan y Ale, los mismos tres participantes que se listaron.
- **"461 bytes of C"**: los 461 bytes son la **RAM** que usa la política en el Arduino (22 %), no el tamaño del código; la Flash es 9,5 KB ([`docs/luigi-sim2real-case.md`](../../../docs/luigi-sim2real-case.md)). Decirlo bien si sale en una entrevista.
- **"30-year Rockwell engineer"** y **"Venezuela's largest factories"** (video): José González, ZAKA, "casi 30 años" automatizando plantas, integrador Rockwell ([`docs/zaka-meeting.md`](../../../docs/zaka-meeting.md)). "Las fábricas más grandes de Venezuela" no está documentado: `TODO(ale)` confirmar o suavizar.
- **"first design partner"**: con ZAKA hay una reunión de 2 horas y trabajo sobre sus planos DWG reales; no hay contrato ni pago. No decir "cliente".

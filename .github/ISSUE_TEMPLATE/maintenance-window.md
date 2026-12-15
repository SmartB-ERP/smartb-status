---
name: Maintenance window
about: Announce a planned maintenance window (create it BEFORE the window starts)
title: "C-YYYY-NNN <system> <what>"
labels: maintenance
assignees: ''

---

<!--
start: 2026-12-18T18:40:00+08:00
end: 2026-12-18T19:40:00+08:00
expectedDown: m01, m02
-->

Window (MYT): dd/mm hh:mm-hh:mm, expected downtime <n> min.
Change: C-YYYY-NNN. Register row: M-YYYY-NNN.

<!--
How to fill (delete nothing above this line except the example values):
- title: the change-log id first, then the system (prod3, prod2, ai-server, smartb-os) and a short neutral reason.
- start/end: ISO time with the +08:00 (MYT) offset.
- expectedDown: comma-separated slugs (m01 ... m40) of the monitors the window covers.
- No client names, hostnames or addresses: this repository is public.
-->

# Changes by Nellika

This is Odoo 18.0 Community Edition (https://github.com/odoo/odoo, branch
`18.0`) with the changes below. It is the Odoo source code that RapidOS is
built from. Odoo is copyright Odoo S.A. and licensed under the LGPL v3; see
`LICENSE` and `COPYRIGHT`. The changes are under the same licence.

Based on odoo/odoo commit `bc6b1bb6d6660f574d7cebd33338b066debaf97d`
(29 December 2026). The git history shows every change in full.

| Date | Changed | What |
|---|---|---|
| 2026-12-11 | `odoo/addons/base/models/ir_module.py` | `NCL-1.0` (Nellika Commercial License) added to the licences a module can declare |
| 2026-12-29 | `addons/mail/__manifest__.py`, `addons/l10n_tw_edi_ecpay/__manifest__.py` | Layout of the description corrected, so that it renders without errors |
| 2026-12-29 | `i18n/th.po` in 43 modules | Thai wording of 163 terms |
| 2026-12-29 | `addons/iot_base` | Added: the Odoo 19 Community module (Odoo S.A., LGPL v3), with one import changed for Odoo 18 in `static/src/network_utils/longpolling.js` |
| 2026-12-29 | `addons/web/i18n/th.po` | Thai text of the question Odoo asks before a link runs a server action (3 terms) |
| 2026-12-30 | `odoo/addons/base/models/ir_module.py` | Every version of the Nellika Commercial License, `NCL-1.0` to `NCL-9.9`, added to the licences a module can declare |

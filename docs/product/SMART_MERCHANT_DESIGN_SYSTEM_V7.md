# Smart Merchant V7 design system

Status: design specification. Tokens and journeys require implementation and accessibility acceptance on Flutter and web.

## Visual foundation

| Token | Light proposal | Dark proposal | Use |
| --- | --- | --- | --- |
| text.primary | `#142C38` | `#EAF1F4` | Primary text and headings |
| action.primary | `#087F75` | `#55C9B8` | Primary button background and visible selection |
| action.onPrimary | `#FFFFFF` | `#10232D` | Content on primary action |
| action.soft | `#E8F2EF` | `#1A3441` | Selected or informational surface |
| surface.page | `#F5F7FA` | `#10232D` | Application canvas |
| surface.panel | `#FFFFFF` | `#1A3441` | Lists, forms and dialogs |
| accent.premium | `#D4A45D` | `#D4A45D` | Optional accent with tested foreground |

Use a modern Arabic font with legible digits and diacritics. Evaluate IBM Plex Sans Arabic and Tajawal with Arabic and Latin labels, SAR and tabular financial values. Use logical alignment and spacing, 4-point spacing increments, 16-point mobile body size and at least 44-point touch targets as starting design values. In dark mode define semantic surface, text, action and status tokens independently and test them with user themes. Keep readable contrast at WCAG 2.2 AA, including disabled/status interpretation, focus indication and graphs. Combine icon/text with status color.

Calculated starting contrast is 4.88:1 for white text on the light primary action and 8.02:1 for dark text on the dark primary action. Proposed body text on the page canvas is 13.52:1 light and 14.14:1 dark. Verify every rendered state, including theme overrides, focus and status.

## Owner home and navigation

1. Top bar shows the active organization and a scoped switcher. Date and branch selections are visible and persist per organization. Clear stale data and pending client state when context changes.
2. Lead with up to four permitted measurements or actions. Use «المبالغ المحصّلة» and «المبالغ المتبقية» only when the collection contract is available. Display the authoritative range and source. Identify operator-recorded payment evidence in the corresponding detail.
3. Show «يحتاج انتباهك» when there are actionable issues, with an owner, severity or age where supported and a direct link to resolve each item. Recent activity follows the exceptions.
4. On compact screens use four bottom destinations «الرئيسية»، «العمليات»، «المالية»، «المزيد». Use responsive side navigation when persistent labels and detail panes fit. Optional module visibility follows entitlements and authorization.

The first collections journey is read-only under issue #45. Open finance → «التحصيل» → charge list → receipt history. The default list shows client, booking date, original amount, collected amount, outstanding amount and a text payment state. Search/filter tools follow authorized API capabilities. A mobile row puts the outstanding amount and state first and shows supporting amounts in the expanded detail. On large screens use a semantic table. Expose page controls with stable order. Hide customer contact information and approval notes from the list. Receipt entry remains a distinct permissioned workflow after read-only acceptance.

## Interaction and states

| Component or state | Behavior |
| --- | --- |
| Forms and commands | Visible accessible labels, inline errors with focus transfer, explicit confirmation and a durable pending-command identity when applicable |
| Lists and tables | Semantic headers, visible sorting/filtering, keyboard access, announcement of page changes, RTL logical alignment and exact decimal display |
| Dialogs and bottom sheets | Focus the heading or first useful action, contain focus on web, close using an accessible control, restore focus to the trigger |
| Loading | Keep the screen title and filters stable and announce a concise state. Prevent stale figures from the previous organization |
| Empty and unavailable | Use «لا توجد حركات في الفترة المحددة» for a verified empty period and explain missing sources or incomplete data where appropriate |
| Stale or partial | Include source and last successful synchronization time, accessible status text and permitted retry or reconciliation action |
| Error or no access | Explain the failed operation in the selected language and expose an applicable recovery action. Role restrictions are verified by the server |
| Unknown financial result | Show «جارٍ التحقق من العملية» and offer lookup by original request identity. Any authorized resend uses the same payload and identity |
| Charts | Use only when they answer a decision question. Include a text or table equivalent and preserve exact values in details |

## Localization and verification

Centralize Arabic and English string keys and pluralization, number/date preferences and safe bidirectional isolation for mixed strings, account codes and amounts. Maintain separate accessible labels for icon-only controls. Use the display locale for reading and retain exact decimal strings in the command contract. Mirror directional navigation only where meaningful. Respect text scaling and reduced motion.

Acceptance covers Arabic RTL and English LTR on compact, tablet and desktop layouts, light and dark themes, keyboard focus order and visibility, screen readers, blocked permissions, organization switching, long translations, 200% web zoom, large text on mobile, slow or offline network, and status announcement. Run WCAG 2.2 AA checks and record manual results on actual screens before toggling launch visibility. Target measurable user flows and web LCP ≤ 2.5 s, CLS ≤ 0.1 and INP ≤ 200 ms under representative load.

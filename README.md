# CP Engineering Hub – Free Engineering Calculators

Static, browser-side tools for pipeline and cathodic-protection engineering. No user-entered calculator data is sent to a server.

## Calculators

- **Pipe external surface area:** `index.html`
  - Supports diameter: mm, cm, m, inch, ft.
  - Supports length: mm, cm, m, km, inch, ft.
  - Reports m², ft², cm², mm², km² and in².
  - Formula: A = π × OD × L, with dimensions converted to metres.
- **Magnesium anode series resistor:** `magnesium-anode-resistor-calculator.html`
  - Accepts signed anode and pipe potentials on the same reference-electrode basis.
  - Accepts design current in mA or A.
  - Accepts fixed circuit resistance and configurable power-rating margin.
  - Rejects non-positive driving voltage and infeasible negative/zero series-resistance cases.
  - Reports preliminary resistor resistance and dissipation; engineering verification remains mandatory.
- **CIPS Health Monitor MVP:** `cips-health-monitor.html`

## Verification cases

### Pipe surface area
| Inputs | Expected result |
|---|---:|
| OD 610 mm, length 1 km | 1,916.3715 m² |
| OD 500 mm, length 10 m | 15.7080 m² |
| OD 20 inch, length 100 ft | 48.6439 m² |
| Blank, zero, or negative dimensions | Reject input |

### Magnesium resistor
| Inputs | Expected result |
|---|---:|
| Eanode −1.50 V; Epipe −0.65 V; I 500 mA; Rfixed 0.70 Ω; margin 2× | Vdrive 0.85 V; Rtotal 1.70 Ω; Rseries 1.00 Ω; P 0.25 W; power screen 0.50 W |
| Same potentials/current; Rfixed 1.80 Ω | Reject as infeasible; never recommend a negative resistor |
| Current 0, missing inputs, margin below 1× | Reject input |

## Free deployment

The repository includes `.github/workflows/deploy.yml`, which publishes the repository root to GitHub Pages on each push to `main` and supports manual workflow dispatch. GitHub Pages must be enabled for this repository with **GitHub Actions** as the build/deployment source.

Expected project URL (available only after Pages deployment succeeds):
`https://awajid683-ctrl.github.io/cp-engineering-hub/`

## Engineering disclaimer

These calculators are preliminary estimating aids, not design approvals or CP compliance assessments. Verify units, measurement conditions, reference electrode, loaded circuit voltage, resistance, equipment derating, project specifications and applicable standards before procurement, installation or operational decisions.

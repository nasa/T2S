## Verification: PASS

A67, BREPcode: RandoTechNerd, [pull request #6](https://github.com/nasa/T2S/pull/6). Checked against v0.56, with M6 as updated after v0.56 to allow printable alloys.

| Check | Result | Detail |
| :--- | :--- | :--- |
| M1 Strength | PASS | x 12.4, y 13.4, z 12.9 MPa (limit 184) |
| M2 Frequency | PASS | 105.6 Hz (floor 100) |
| M3 Mass | PASS | 0.0491 kg (no limit) |
| M4 Keep-outs | PASS | no material in any keep-out or behind a slab |
| M5 Interfaces | PASS | all 4 holes found |
| M6 Material | PASS | Analysed with the case values for Aluminum 6061-T6. A printable 6061 such as A6061-RAM2 (T6) is accepted. The design also passes with the lowest published A6061-RAM2 yield we found, 260 MPa (limit 173 MPa); its published modulus, 76 GPa, is higher than the case value |
| M7 Manufacturable | PASS | Judged by the maintainer |
| M8 Installable | PASS | Judged by the maintainer. The bracket goes on the component first |

| | Submitted | Verified |
| :--- | ---: | ---: |
| Mass (kg) | 0.04907 | 0.04907 |
| First frequency (Hz) | 105.4 | 105.6 |
| Max von Mises x (MPa) | 12.1 | 12.4 |
| Max von Mises y (MPa) | 13.3 | 13.4 |
| Max von Mises z (MPa) | 15.1 | 12.9 |

Suggestions, not required:
- Threading only the first 6 to 8 mm of the mounting holes would be easier than tapping the full 17.5 mm, and still meets the 1.5 D rule.
- Powder leaves the closed cavity only through two 3 mm holes. Larger or extra holes would make it easier to clear and inspect.

Checked with CalculiX and Gmsh, second-order tetrahedra, two meshes (92,332 and 149,403 nodes). Extra-credit claims were not checked.

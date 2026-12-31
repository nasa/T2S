## Verification: PASS

A66, BREPcode: RandoTechNerd, [pull request #5](https://github.com/nasa/T2S/pull/5). Checked against v0.56, with M6 as updated after v0.56 to allow printable alloys.

| Check | Result | Detail |
| :--- | :--- | :--- |
| M1 Strength | PASS | x 18.4, y 15.4, z 15.3 MPa (limit 184) |
| M2 Frequency | PASS | 109.2 Hz (floor 100) |
| M3 Mass | PASS | 0.0215 kg (no limit) |
| M4 Keep-outs | PASS | no material in any keep-out or behind a slab |
| M5 Interfaces | PASS | all 4 holes found |
| M6 Material | PASS | Analysed with the case values for Aluminum 6061-T6. A printable 6061 such as A6061-RAM2 (T6) is accepted. The design also passes with the lowest published A6061-RAM2 yield we found, 260 MPa (limit 173 MPa); its published modulus, 76 GPa, is higher than the case value |
| M7 Manufacturable | PASS | Judged by the maintainer |
| M8 Installable | PASS | Judged by the maintainer. The bracket goes on the component first |

| | Submitted | Verified |
| :--- | ---: | ---: |
| Mass (kg) | 0.02148 | 0.02148 |
| First frequency (Hz) | 108.7 | 109.2 |
| Max von Mises x (MPa) | 21.8 | 18.4 |
| Max von Mises y (MPa) | 16.6 | 15.4 |
| Max von Mises z (MPa) | 17.7 | 15.3 |

Suggestions, not required:
- Threading only the first 6 to 8 mm of the mounting holes would be easier than tapping the full 17.5 mm, and still meets the 1.5 D rule.
- Powder leaves the closed cavity only through two 3 mm holes. Larger or extra holes would make it easier to clear and inspect.

Checked with CalculiX and Gmsh, second-order tetrahedra, two meshes (87,126 and 143,882 nodes). Extra-credit claims were not checked.

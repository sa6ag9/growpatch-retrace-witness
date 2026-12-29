# GrowPatch Retrace + Witness

Preserve reviewed surfaces and find possible jumps between windings.

Retrace traces competing CT interfaces from a trusted start, makes one depth
choice per ray, and can freeze a reviewed chart exactly during expansion.
Witness ranks where to inspect first using CT return paths to the trusted
center. CPU tools, no learned weights.

Worked on measured 7.91 µm CT from P.Herc. Paris 4, P.Herc. Paris 3 and
P.Herc. 332. On 58 historical Paris 4 cubes, neighboring-sheet limits reduced
wrong-sheet hits from 37,221 to 24,600 over 462 scored starts. A review map
flagging 2.55% of the ordinary proposal found 15,447 wrong-sheet hits.
Calibrated denser reconstruction reduced mean absolute normal error by 18.3%
(Paris 3) and 30.7% (P.Herc. 332) versus bicubic interpolation, winning all
nine survey windows. Witness return-path ranking exposed 4,358 wrong-sheet
returns on 117 starts versus 3,980 on 106 for the existing disagreement rule;
paired intervals include zero, so generalization is not claimed. Automatic
whole-chart selection failed its criterion and is not recommended. No newly
read text or external adoption is claimed.

Source is published in this repository under MIT (see
`scripts/growpatch-retrace/`, the corrected source exactly as reviewed in
ScrollPrize/villa PR #3137), for the separate linked-tool route the villa
review recommended. Data: EduceLab-Scrolls dataset. We acknowledge
Udeme Ekanem's published GrowPatch controls and scoring work, and the
contributors who created the archived surfaces and annotations.

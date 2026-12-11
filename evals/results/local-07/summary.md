## sonnet

| metric | conventions_concise | conventions_v6b | conventions_v6b_ste | conventions_v6b_rules |
|---|---|---|---|---|
| n | 111 | 111 | 111 | 111 |
| reader_coverage | 111/111 | 111/111 | 111/111 | 111/111 |
| comprehension | 0.896 | 0.913 | 0.904 | 0.89 |
| comprehension_not_stated | 0.06 | 0.042 | 0.054 | 0.06 |
| followup_rate | 0.57 | 0.42 | 0.43 | 0.52 |
| reader_agreement | 0.83 | 0.88 | 0.85 | 0.79 |
| followup_types | {'aclaracion': 27, 'dato': 35, 'ejemplo': 1} | {'dato': 26, 'ejemplo': 2, 'aclaracion': 19} | {'aclaracion': 18, 'dato': 28, 'ejemplo': 2} | {'aclaracion': 20, 'dato': 34, 'ejemplo': 4} |
| answer_first | 0.92 | 0.98 | 0.95 | 0.94 |
| tokens_to_understand_total | 226791 | 258797 | 248829 | 259795 |
| tokens_to_understand_median | 1689 | 1592 | 1702 | 1900 |
| output_tokens_median | 1132 | 1333 | 1278 | 1323 |
| input_tokens_median | 28725 | 28866 | 28899 | 28913 |
| words_total_median | 238 | 263 | 255 | 257 |
| words_median | 226 | 236 | 227 | 225 |
| facts_kept | 0.88 | 0.874 | 0.855 | 0.857 |
| conditions_kept | 0.879 | 0.882 | 0.866 | 0.85 |
| contradicted | 3 | 1 | 1 | 2 |
| incorrect | 29 | 44 | 45 | 42 |
| violations_per100 | 1.26 | 1.37 | 1.15 | 0.83 |
| voseo_share | 1.0 | 1.0 | 1.0 | 1.0 |
| diagram_rate_structure | 0 | 0 | 0 | 0 |
| diagram_rate_flat | 0 | 0 | 0 | 0 |
| diagram_errors | 0 | 0 | 0 | 0 |

Change vs `baseline` (per-case median, 95% CI):


By group of cases:

**flow**

| metric | conventions_concise | conventions_v6b | conventions_v6b_ste | conventions_v6b_rules |
|---|---|---|---|---|
| n | 27 | 27 | 27 | 27 |
| followup_rate | 0.85 | 0.74 | 0.74 | 0.78 |
| facts_kept | 0.981 | 0.956 | 0.975 | 0.975 |
| conditions_kept | 0.989 | 0.957 | 1.0 | 0.989 |
| incorrect | 0 | 2 | 3 | 1 |
| words_median | 272 | 287 | 290 | 271 |
| diagram_rate | 0 | 0 | 0 | 0 |

**precision**

| metric | conventions_concise | conventions_v6b | conventions_v6b_ste | conventions_v6b_rules |
|---|---|---|---|---|
| n | 12 | 12 | 12 | 12 |
| followup_rate | 0 | 0 | 0 | 0 |
| facts_kept | 0.863 | 0.863 | 0.882 | 0.863 |
| conditions_kept | 0.967 | 0.967 | 1.0 | 0.967 |
| incorrect | 4 | 3 | 3 | 0 |
| words_median | 161.5 | 181.0 | 147.5 | 152.0 |
| diagram_rate | 0 | 0 | 0 | 0 |

**conditional**

| metric | conventions_concise | conventions_v6b | conventions_v6b_ste | conventions_v6b_rules |
|---|---|---|---|---|
| n | 9 | 9 | 9 | 9 |
| followup_rate | 0.56 | 0.33 | 0.44 | 0.67 |
| facts_kept | 0.879 | 0.97 | 0.848 | 0.848 |
| conditions_kept | 0.852 | 0.963 | 0.815 | 0.815 |
| incorrect | 2 | 3 | 5 | 5 |
| words_median | 83 | 125 | 106 | 111 |
| diagram_rate | 0 | 0 | 0 | 0 |

**report**

| metric | conventions_concise | conventions_v6b | conventions_v6b_ste | conventions_v6b_rules |
|---|---|---|---|---|
| n | 12 | 12 | 12 | 12 |
| followup_rate | 0.42 | 0 | 0.25 | 0.33 |
| facts_kept | 1.0 | 0.98 | 0.961 | 0.961 |
| conditions_kept | 1.0 | 1.0 | 1.0 | 1.0 |
| incorrect | 3 | 3 | 2 | 6 |
| words_median | 128.0 | 131.0 | 127.5 | 131.0 |
| diagram_rate | 0 | 0 | 0 | 0 |

**functional**

| metric | conventions_concise | conventions_v6b | conventions_v6b_ste | conventions_v6b_rules |
|---|---|---|---|---|
| n | 24 | 24 | 24 | 24 |
| followup_rate | 0.92 | 0.79 | 0.62 | 0.83 |
| facts_kept | 0.689 | 0.726 | 0.644 | 0.696 |
| conditions_kept | 0.603 | 0.667 | 0.556 | 0.587 |
| incorrect | 11 | 17 | 15 | 17 |
| words_median | 332.5 | 352.5 | 340.5 | 333.0 |
| diagram_rate | 0 | 0 | 0 | 0 |

**other**

| metric | conventions_concise | conventions_v6b | conventions_v6b_ste | conventions_v6b_rules |
|---|---|---|---|---|
| n | 27 | 27 | 27 | 27 |
| followup_rate | 0.3 | 0.19 | 0.22 | 0.26 |
| facts_kept | 0.91 | 0.868 | 0.875 | 0.84 |
| conditions_kept | 0.92 | 0.88 | 0.893 | 0.827 |
| incorrect | 9 | 16 | 17 | 13 |
| words_median | 211 | 216 | 211 | 199 |
| diagram_rate | 0 | 0 | 0 | 0 |


Blind preference (each arm vs `baseline`):


Blind preference (each arm vs `conventions_concise`):

- conventions_v6b: {'conventions_v6b': 60, 'tie': 1, 'conventions_concise': 50, 'n': 111, 'by_group': {'flow': {'conventions_v6b': 13, 'tie': 0, 'conventions_concise': 14, 'n': 27}, 'precision': {'conventions_v6b': 5, 'tie': 0, 'conventions_concise': 7, 'n': 12}, 'conditional': {'conventions_v6b': 3, 'tie': 0, 'conventions_concise': 6, 'n': 9}, 'report': {'conventions_v6b': 8, 'tie': 0, 'conventions_concise': 4, 'n': 12}, 'functional': {'conventions_v6b': 18, 'tie': 0, 'conventions_concise': 6, 'n': 24}, 'other': {'conventions_v6b': 13, 'tie': 1, 'conventions_concise': 13, 'n': 27}}}
- conventions_v6b_ste: {'conventions_v6b_ste': 63, 'tie': 1, 'conventions_concise': 47, 'n': 111, 'by_group': {'flow': {'conventions_v6b_ste': 13, 'tie': 0, 'conventions_concise': 14, 'n': 27}, 'precision': {'conventions_v6b_ste': 6, 'tie': 0, 'conventions_concise': 6, 'n': 12}, 'conditional': {'conventions_v6b_ste': 4, 'tie': 0, 'conventions_concise': 5, 'n': 9}, 'report': {'conventions_v6b_ste': 6, 'tie': 0, 'conventions_concise': 6, 'n': 12}, 'functional': {'conventions_v6b_ste': 19, 'tie': 0, 'conventions_concise': 5, 'n': 24}, 'other': {'conventions_v6b_ste': 15, 'tie': 1, 'conventions_concise': 11, 'n': 27}}}
- conventions_v6b_rules: {'conventions_v6b_rules': 54, 'tie': 1, 'conventions_concise': 56, 'n': 111, 'by_group': {'flow': {'conventions_v6b_rules': 13, 'tie': 0, 'conventions_concise': 14, 'n': 27}, 'precision': {'conventions_v6b_rules': 5, 'tie': 0, 'conventions_concise': 7, 'n': 12}, 'conditional': {'conventions_v6b_rules': 4, 'tie': 0, 'conventions_concise': 5, 'n': 9}, 'report': {'conventions_v6b_rules': 7, 'tie': 0, 'conventions_concise': 5, 'n': 12}, 'functional': {'conventions_v6b_rules': 16, 'tie': 0, 'conventions_concise': 8, 'n': 24}, 'other': {'conventions_v6b_rules': 9, 'tie': 1, 'conventions_concise': 17, 'n': 27}}}

Blind preference (each arm vs `conventions_v6b`):

- conventions_v6b_ste: {'conventions_v6b_ste': 66, 'tie': 0, 'conventions_v6b': 45, 'n': 111, 'by_group': {'flow': {'conventions_v6b_ste': 16, 'tie': 0, 'conventions_v6b': 11, 'n': 27}, 'precision': {'conventions_v6b_ste': 9, 'tie': 0, 'conventions_v6b': 3, 'n': 12}, 'conditional': {'conventions_v6b_ste': 7, 'tie': 0, 'conventions_v6b': 2, 'n': 9}, 'report': {'conventions_v6b_ste': 4, 'tie': 0, 'conventions_v6b': 8, 'n': 12}, 'functional': {'conventions_v6b_ste': 15, 'tie': 0, 'conventions_v6b': 9, 'n': 24}, 'other': {'conventions_v6b_ste': 15, 'tie': 0, 'conventions_v6b': 12, 'n': 27}}}
- conventions_v6b_rules: {'conventions_v6b_rules': 48, 'tie': 0, 'conventions_v6b': 63, 'n': 111, 'by_group': {'flow': {'conventions_v6b_rules': 13, 'tie': 0, 'conventions_v6b': 14, 'n': 27}, 'precision': {'conventions_v6b_rules': 5, 'tie': 0, 'conventions_v6b': 7, 'n': 12}, 'conditional': {'conventions_v6b_rules': 5, 'tie': 0, 'conventions_v6b': 4, 'n': 9}, 'report': {'conventions_v6b_rules': 3, 'tie': 0, 'conventions_v6b': 9, 'n': 12}, 'functional': {'conventions_v6b_rules': 8, 'tie': 0, 'conventions_v6b': 16, 'n': 24}, 'other': {'conventions_v6b_rules': 14, 'tie': 0, 'conventions_v6b': 13, 'n': 27}}}

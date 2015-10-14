# Master Property List

## Properties

### Layout

property       | abbr    | commit  | status  | notes
-------------- | ------- | ------- | ------- | -----
display        | `.!d:`  | a1a4b80 | stable  |
position       | `.!ps:` | 790c49b | stable  |
float          | `.!fl:` | 18d1ebd | stable  |
clear          | `.!cl:` | 18d1ebd | stable  |
z-index        | xxxxxxx | xxxxxxx | removed | too many possible values
vertical-align | `.!va:` | c7acec7 | stable  |

### Box Structure

property   | abbr    | commit  | status  | notes
---------- | ------- | ------- | ------- | -----
box-sizing | `.!b:`  | b10a286 | beta    |
width      | `.!w:`  | a74a2f7 | stable  |
height     | `.!h:`  | xxxxxxx | on hold | may use width values
padding    | `.!p:`  | 62d919c | stable  |
margin     | `.!m:`  | 2137166 | stable  |
*flexbox-related properties* | xxxxxxx | xxxxxxx | xxxxxxx | see [this page]()
transform  | xxxxxxx | xxxxxxx | removed | too many possible values

### Text Structure

property       | abbr    | commit  | status  | notes
-------------- | ------- | ------  | ------- | -----
font-style     | `.!fs:` | cef5817 | stable  |
font-variant   | `.!fv:` | 2fc3b9d | stable  |
font-weight    | `.!fw:` | 3ac1a52 | stable  |
font-size      | `.!fz:` | d4df191 | stable  | h1–h6 values from xmeter
font-family    | `.!ff:` | c4d79cd | stable  |
line-height    | xxxxxxx | xxxxxxx | on hold | may only add support for `0`
letter-spacing | xxxxxxx | xxxxxxx | on hold | may only add support for `0`
word-spacing   | xxxxxxx | xxxxxxx | on hold | may only add support for `0`
text-align     | `.!ta:` | 82b24a1 | stable  | `justify-all` not supported
text-indent    | xxxxxxx | xxxxxxx | on hold | may only add support for `0`
white-space    | `.!ws:` | 0868329 | stable  |
overflow-wrap  | `.!ww:` | xxxxxxx | on hold | formerly `word-wrap`
page-break-before, page-break-after | `.!pbb:`, `.!pba:`| e8aa4b0 | stable |

### Box Cosmetics

property              | abbr    | commit  | status  | notes
--------------------- | ------- | ------- | ------- | -----
border                | xxxxxxx | xxxxxxx | removed | too many possible values
outline               | xxxxxxx | xxxxxxx | removed | too many possible values
box-shadow            | xxxxxxx | xxxxxxx | removed | too many possible values
background-image      | `.!bi:` | 25dc49b | stable  |
background-size       | `.!bz:` | 7f839d4 | beta    |
background-repeat     | `.!br:` | 7f839d4 | beta    |
background-attachment | `.!ba:` | 7f839d4 | beta    |
background-origin     | `.!bo:` | 7f839d4 | beta    |
background-clip       | `.!bx:` | 7f839d4 | beta    |
background-color      | `.!bc:` | ad184b0 | stable  | opinionated sol/lun colors supported
overflow              | `.!of`  | xxxxxxx | on hold |
opacity               | `.!op`  | xxxxxxx | on hold | may add `0` and `1`
visibility            | `.!v:`  | d02123b | stable  |

### Text Cosmetics

property            | abbr     | commit  | status  | notes
------------------- | ------   | ------- | ------- | -----
text-rendering      | `.!tr`   | e577c56 | stable  |
text-transform      | `.!tt:`  | 3e3e6a6 | stable  |
text-decoration     | `.!td:`  | d309977 | stable  |
text-shadow         | xxxxxxx  | xxxxxxx | removed | too many possible values
text-overflow       | xxxxxxx  | xxxxxxx | on hold |
list-style-type     | `.!lst:` | 25f12a4 | stable  |
list-style-position | `.!lsp:` | 3456b7d | stable  |
list-style-image    | `.!lsi:` | 7598627 | stable  |
color               | `.!c:`   | a12c6a9 | stable  | opinionated sol/lun colors supported
cursor              | xxxxxxx  | xxxxxxx | removed |  too many possible values
transition          | xxxxxxx  | xxxxxxx | removed | too many possible values

## Statuses

### Stable (green)
The following properties are fullyl supported on the `gh-pages` (master) branch, and are released.

### Beta (yellow)
The work on these properties has been complete, on the `dev` branch, and will be released soon.

### On Hold (blue)
These properties are not supported yet but may become supported in the future.

### Removed (gray)
A decision has been made to abandon support for these properties now and in the future.

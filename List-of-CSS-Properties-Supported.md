# Master Property List

## Properties

### Layout

property        | abbr    | commit  | status  | notes
--------        | ----    | ------  | ------  | -----
display         | `.-d`   | a1a4b80 | stable  |
position        | `.-ps`  | 790c49b | stable  | and `sticky`
left            | `.-l`   | c5fecb2 | stable  |
right           | `.-r`   | c5fecb2 | stable  |
top             | `.-t`   | c5fecb2 | stable  |
bottom          | `.-b`   | c5fecb2 | stable  |
float           | `.-fl`  | 18d1ebd | stable  |
clear           | `.-cl`  | 18d1ebd | stable  |
z-index         | `.-z`   | 2856ac6 | stable  | uses same values of (flex-) order
vertical-align  | `.-va`  | c7acec7 | stable  |
flex-direction  | `.-xd`  | 6f068f6 | stable  |
flex-wrap       | `.-xw`  | 6f068f6 | stable  |
justify-content | `.-xjc` | 10f62d0 | stable  | old abbr: `.-jc`
align-content   | `.-xac` | 6f068f6 | stable  | old abbr: `.-xc`
align-items     | `.-xai` | 6f068f6 | stable  | old abbr: `.-xi`
align-self      | `.-xas` | 6f068f6 | stable  | old abbr: `.-xs`
order           | `.-xo`  | 6aa1a72 | stable  | old abbr: `.-o`
flex            | `.-x`   | dd4f1bb | beta    | values same as percentages from width

### Box Structure

property   | abbr   | commit  | status  | notes
--------   | ----   | ------  | ------  | -----
box-sizing | `.-kz` | b10a286 | stable  | old abbr `.-xz`
width      | `.-w`  | a74a2f7 | stable  |
height     | `.-h`  | xxxxxxx | on hold | may use width values
padding    | `.-p*` | 62d919c | stable  |
margin     | `.-m*` | 2137166 | stable  |
transform  | xxxxxx | xxxxxxx | removed | too many possible values

### Text Structure

property       | abbr   | commit  | status  | notes
--------       | ----   | ------  | ------  | -----
font-style     | `.-fs` | cef5817 | stable  |
font-variant   | `.-fv` | 2fc3b9d | stable  |
font-weight    | `.-fw` | 3ac1a52 | stable  | `400` replaces `4` (etc.) in v0.9.0+
font-size      | `.-fz` | d4df191 | stable  | powers of 2 multiples of 16px
font-family    | `.-ff` | c4d79cd | stable  |
line-height    | `.-lh` | be44488 | stable  |
letter-spacing | `.-ls` | 24a0983 | stable  |
word-spacing   | `.-ws` | 38f5435 | stable  |
text-align     | `.-ta` | 82b24a1 | stable  | `justify-all` not supported
text-indent    | `.-ti` | 070952a | stable  |
white-space    | `.-sp` | 0868329 | stable  | `each-line`, `hanging` not supported
overflow-wrap  | `.-ww` | a6656c5 | stable  | formerly `word-wrap`
column-count   | `.-cc` | d3b5c42 | stable  |
column-width   | `.-cw` | 99dae57 | stable  |
page-break-before, page-break-after | `.-pbb`, `.-pba`| e8aa4b0 | stable |

### Box Cosmetics

property              | abbr    | commit  | status  | notes
--------              | ----    | ------  | ------  | -----
border                | xxxxxxx | xxxxxxx | removed | too many possible values
border-width          | `.-r*w` | xxxxxxx | on hold | adding in v0.9.0+
border-style          | `.-r*s` | bbbb455 | stable  |
border-color          | `.-r*c` | 0001b5a | stable  |
border-radius         | `.-r*r` | xxxxxxx | on hold | adding in v0.9.0+
outline               | xxxxxxx | xxxxxxx | removed | too many possible values
background-image      | `.-bi`  | 25dc49b | stable  |
background-position   | `.-bp`  | 0a81684 | stable  |
background-size       | `.-bz`  | 7f839d4 | stable  |
background-repeat     | `.-br`  | 7f839d4 | stable  | `space`, `round` not supported
background-attachment | `.-ba`  | 7f839d4 | stable  |
background-origin     | `.-bo`  | 7f839d4 | stable  |
background-clip       | `.-bk`  | 7f839d4 | stable  |
background-color      | `.-bc`  | ad184b0 | stable  |
box-shadow            | `.-ks`  | e12ff9e | stable  | old abbr `.-xs`
overflow              | `.-of`  | 74a1393 | stable  |
opacity               | `.-o`   | 5e327a4 | stable  | `0`, `0.5`, and `1` supported
visibility            | `.-v`   | d02123b | stable  |

### Text Cosmetics

property            | abbr    | commit  | status  | notes
--------            | ----    | ------  | ------  | -----
text-rendering      | `.-tr`  | xxxxxxx | removed | not a CSS property (added in e577c56, removed in 6b3d287)
text-transform      | `.-tt`  | 3e3e6a6 | stable  |
text-decoration     | `.-td`  | d309977 | stable  |
text-shadow         | `.-ts`  | e12ff9e | stable  |
text-overflow       | `.-to`  | 6c1dcfc | stable  |
list-style-type     | `.-lst` | 25f12a4 | stable  |
list-style-position | `.-lsp` | 3456b7d | stable  |
list-style-image    | `.-lsi` | 7598627 | stable  |
quotes              | xxxxxxx | xxxxxxx | removed | other than `none`, values are strings
color               | `.-c`   | a12c6a9 | stable  |

### Other

property   | abbr     | commit  | status  | notes
--------   | ----     | ------  | ------  | -----
cursor     | xxxxxxx  | xxxxxxx | removed | too many possible values
transition | xxxxxxx  | xxxxxxx | removed | too many possible values

## Statuses

Status      | Description
------      | -----------
**stable**  | fully supported on the `gh-pages` (master) branch, and released
**beta**    | work has been complete, on the `dev` branch, and will be released soon
**on hold** | not supported yet but may become supported in the future
**removed** | support has been abandoned

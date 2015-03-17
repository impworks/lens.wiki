The following operators exist in LENS, sorted ascending by priority:

<table>
    <tr>
        <td><b>Priority</b></td>
        <td><b>Operators</b></td>
        <td><b>Description</b></td>
    </tr>
    <tr>
        <td rowspan="3">0</td>
        <td>&amp;</td>
        <td>Bitwise AND</td>
    </tr>
    <tr>
        <td>|</td>
        <td>Bitwise OR</td>
    </tr>
    <tr>
        <td>^</td>
        <td>Bitwise XOR</td>
    </tr>
    <tr>
        <td rowspan="4">1</td>
        <td>&amp;&amp;</td>
        <td>Boolean AND</td>
    </tr>
    <tr>
        <td>||</td>
        <td>Boolean OR</td>
    </tr>
    <tr>
        <td>^^</td>
        <td>Boolean XOR</td>
    </tr>
    <tr>
        <td>not</td>
        <td>Unary boolean negation</td>
    </tr>
    <tr>
        <td rowspan="6">2</td>
        <td>==</td>
        <td>Equal</td>
    </tr>
    <tr>
        <td>&lt;&gt;</td>
        <td>Not Equal</td>
    </tr>
    <tr>
        <td>&lt;</td>
        <td>Less</td>
    </tr>
    <tr>
        <td>&lt;=</td>
        <td>Less or equal</td>
    </tr>
    <tr>
        <td>&gt;</td>
        <td>Greater</td>
    </tr>
    <tr>
        <td>&gt;=</td>
        <td>Greater or equal</td>
    </tr>
    <tr>
        <td rowspan="2">3</td>
        <td>&lt;:</td>
        <td>Shift left</td>
    </tr>
    <tr>
        <td>:&gt;</td>
        <td>Shift right / function composition</td>
    </tr>
    <tr>
        <td rowspan="3">4</td>
        <td>+</td>
        <td>Addition / concatenation</td>
    </tr>
    <tr>
        <td>-</td>
        <td>Subtraction</td>
    </tr>
    <tr>
        <td>-</td>
        <td>Unary negation</td>
    </tr>
    <tr>
        <td rowspan="3">5</td>
        <td>*</td>
        <td>Multiplication / repetition</td>
    </tr>
    <tr>
        <td>/</td>
        <td>Division</td>
    </tr>
    <tr>
        <td>%</td>
        <td>Division remainder</td>
    </tr>
    <tr>
        <td>6</td>
        <td>**</td>
        <td>Raise to power</td>
    </tr>
</table>

### Notes

* Custom overloaded operators are supported.
* `&&` and `||` operators are short-circuit. This means that the rightside expression may not be executed if the result can be determined by the value of the leftside expression. This feature is useful, but should be used with caution.
* The `:>` operator can be used to compose functions.
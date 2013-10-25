The following operators exist in LENS, sorted ascending by priority:

<table>
    <tr>
        <td><b>Priority</b></td>
        <td><b>Operators</b></td>
        <td><b>Description</b></td>
    </tr>
    <tr>
        <td rowspan="4">1</td>
        <td><pre>&amp;&amp;</pre></td>
        <td>Boolean AND</td>
    </tr>
    <tr>
        <td><pre>||</pre></td>
        <td>Boolean OR</td>
    </tr>
    <tr>
        <td><pre>^^</pre></td>
        <td>Boolean XOR</td>
    </tr>
    <tr>
        <td><pre>not</pre></td>
        <td>Unary boolean negation</td>
    </tr>
    <tr>
        <td rowspan="6">2</td>
        <td><pre>==</pre></td>
        <td>Equal</td>
    </tr>
    <tr>
        <td><pre>&lt;&gt;</pre></td>
        <td>Not Equal</td>
    </tr>
    <tr>
        <td><pre>&lt;</pre></td>
        <td>Less</td>
    </tr>
    <tr>
        <td><pre>&lt;=</pre></td>
        <td>Less or equal</td>
    </tr>
    <tr>
        <td><pre>&gt;</pre></td>
        <td>Greater</td>
    </tr>
    <tr>
        <td><pre>&gt;=</pre></td>
        <td>Greater or equal</td>
    </tr>
    <tr>
        <td rowspan="2">3</td>
        <td><pre>&lt;:</pre></td>
        <td>Shift left</td>
    </tr>
    <tr>
        <td><pre>:&gt;</pre></td>
        <td>Shift right / function composition</td>
    </tr>
    <tr>
        <td rowspan="3">4</td>
        <td><pre>+</pre></td>
        <td>Addition / concatenation</td>
    </tr>
    <tr>
        <td><pre>-</pre></td>
        <td>Subtraction</td>
    </tr>
    <tr>
        <td><pre>-</pre></td>
        <td>Unary negation</td>
    </tr>
    <tr>
        <td rowspan="3">5</td>
        <td><pre>*</pre></td>
        <td>Multiplication / repetition</td>
    </tr>
    <tr>
        <td><pre>/</pre></td>
        <td>Division</td>
    </tr>
    <tr>
        <td><pre>%</pre></td>
        <td>Division remainder</td>
    </tr>
    <tr>
        <td>6</td>
        <td><pre>**</pre></td>
        <td>Raise to power</td>
    </tr>
</table>

### Notes

* Custom overloaded operators are supported.
* `&&` and `||` operators are short-circuit. This means that the rightside expression may not be executed if the result can be determined by the value of the leftside expression. This feature is useful, but should be used with caution.
* The `:>` operator can be used to compose functions.
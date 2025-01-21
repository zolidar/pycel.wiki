# Supported Excel Functions in Pycel

## Currently Supported Functions

| Category              | Function   | Implementation Location      | Notes                        |
| --------------------- | ---------- | ---------------------------- | ---------------------------- |
| Math and Trigonometry | SUM        | src/pycel/excellib.py        | Basic sum with range support |
| Math and Trigonometry | SUMIF      | src/pycel/excellib.py        | Conditional sum              |
| Math and Trigonometry | SUMIFS     | src/pycel/excellib.py        | Multiple criteria sum        |
| Math and Trigonometry | SUMPRODUCT | src/pycel/excellib.py        | Array multiplication and sum |
| Math and Trigonometry | ABS        | src/pycel/excellib.py        | Absolute value               |
| Math and Trigonometry | CEILING    | src/pycel/excellib.py        | Multiple variants supported  |
| Math and Trigonometry | FLOOR      | src/pycel/excellib.py        | Multiple variants supported  |
| Math and Trigonometry | ROUND      | src/pycel/excellib.py        | Standard rounding            |
| Math and Trigonometry | ROUNDDOWN  | src/pycel/excellib.py        | Round towards zero           |
| Math and Trigonometry | ROUNDUP    | src/pycel/excellib.py        | Round away from zero         |
| Math and Trigonometry | POWER      | src/pycel/excellib.py        | Power function               |
| Math and Trigonometry | FACT       | src/pycel/excellib.py        | Factorial                    |
| Math and Trigonometry | FACTDOUBLE | src/pycel/excellib.py        | Double factorial             |
| Math and Trigonometry | MOD        | src/pycel/excellib.py        | Modulo operation             |
| Math and Trigonometry | EVEN       | src/pycel/excellib.py        | Round to even                |
| Math and Trigonometry | ODD        | src/pycel/excellib.py        | Round to odd                 |
| Math and Trigonometry | SIGN       | src/pycel/excellib.py        | Number sign                  |
| Math and Trigonometry | TRUNC      | src/pycel/excellib.py        | Truncate number              |
| Math and Trigonometry | LN         | src/pycel/excellib.py        | Natural logarithm            |
| Math and Trigonometry | LOG        | src/pycel/excellib.py        | Logarithm with base          |
| Statistical           | STDEV.S    | src/pycel/lib/stats.py       | Sample standard deviation    |
| Statistical           | AVERAGE    | src/pycel/lib/stats.py       | Arithmetic mean              |
| Statistical           | COUNT      | src/pycel/lib/stats.py       | Count numbers                |
| Statistical           | COUNTA     | src/pycel/lib/stats.py       | Count non-empty              |
| Statistical           | MAX        | src/pycel/lib/stats.py       | Maximum value                |
| Statistical           | MIN        | src/pycel/lib/stats.py       | Minimum value                |
| Financial             | NPV        | src/pycel/lib/financial.py   | Net Present Value            |
| Financial             | PV         | src/pycel/lib/financial.py   | Present Value                |
| Financial             | IRR        | src/pycel/lib/financial.py   | Internal Rate of Return      |
| Text                  | LEFT       | src/pycel/lib/text.py        | Left substring               |
| Text                  | RIGHT      | src/pycel/lib/text.py        | Right substring              |
| Text                  | MID        | src/pycel/lib/text.py        | Middle substring             |
| Text                  | LEN        | src/pycel/lib/text.py        | String length                |
| Logical               | IF         | src/pycel/lib/logical.py     | Conditional                  |
| Logical               | AND        | src/pycel/lib/logical.py     | Logical AND                  |
| Logical               | OR         | src/pycel/lib/logical.py     | Logical OR                   |
| Logical               | NOT        | src/pycel/lib/logical.py     | Logical NOT                  |
| Logical               | XOR        | src/pycel/lib/logical.py     | Logical XOR                  |
| Lookup                | VLOOKUP    | src/pycel/lib/lookup.py      | Vertical lookup              |
| Lookup                | HLOOKUP    | src/pycel/lib/lookup.py      | Horizontal lookup            |
| Lookup                | INDEX      | src/pycel/lib/lookup.py      | Array indexing               |
| Lookup                | MATCH      | src/pycel/lib/lookup.py      | Position in range            |
| Information           | ISBLANK    | src/pycel/lib/information.py | Check if blank               |
| Information           | ISERR      | src/pycel/lib/information.py | Check if error               |
| Information           | ISERROR    | src/pycel/lib/information.py | Check if any error           |
| Information           | ISNA       | src/pycel/lib/information.py | Check if #N/A                |
| Date and Time         | DATE       | src/pycel/lib/date_time.py   | Create date                  |
| Date and Time         | TIME       | src/pycel/lib/date_time.py   | Create time                  |
| Date and Time         | NOW        | src/pycel/lib/date_time.py   | Current date/time            |
| Date and Time         | TODAY      | src/pycel/lib/date_time.py   | Current date                 |

## Explicitly Unsupported Functions

| Function    | Category              | Reason           |
| ----------- | --------------------- | ---------------- |
| ARABIC      | Math and trigonometry | Excel 2013+ only |
| FORMULATEXT | Lookup and reference  | Excel 2013+ only |
| GAMMA       | Statistical           | Excel 2013+ only |
| GAUSS       | Statistical           | Excel 2013+ only |
| XLOOKUP     | Lookup and reference  | Office 365 only  |
| XMATCH      | Lookup and reference  | Office 365 only  |
| LAMBDA      | Lookup and reference  | Office 365 only  |
| LET         | Lookup and reference  | Office 365 only  |
| SEQUENCE    | Lookup and reference  | Office 365 only  |
| UNIQUE      | Lookup and reference  | Office 365 only  |

## Notes

1. Array formula support is available but with some limitations
2. Table references are supported with limitations
3. Error handling (#DIV/0!, #VALUE!, etc.) is fully implemented
4. Circular references are supported with iteration limits
5. Range operations (union, intersection) are supported

The implementation can be verified in the test files:
python:tests/test_excelformula.py
startLine: 116
endLine: 141

And the error handling implementation:
python:src/pycel/excelutil.py
startLine: 25
endLine: 33

This list is based on thorough analysis of the codebase, particularly:

- Function implementations in src/pycel/lib/\*
- Test files in tests/
- Function metadata in src/pycel/lib/function_info_data.py
- Core formula handling in src/pycel/excelformula.py
- Excel compiler implementation in src/pycel/excelcompiler.py

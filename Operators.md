# Here are all operators and their descriptions in Eul

| Operator | What it does |
|:--------:|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ~ | Pops the first element |
| [ | Pops last element and pushes it to top. |
| ] | Pops the first element and pushes it to bottom. |
| + | Pops first two elements and pushes their sum. |
| - | Pops first two elements, substracts them, and pushes result. |
| * | Pops first two elements, multiplies them, and pushes result. |
| / | Pops first two elements, divides the second by the first, and pushes result. |
| % | Pops first two elements, divides the second by the first, and pushes remeinder. |
| > | Pops first two elements and pushes 1 if the second is greater, 0 if not. |
| < | Pops first two elements and pushes 1 if second is smaller, 0 if not. |
| = | Pops first two elements and pushes 1 if they are equal, 0 if not. |
| & | Pops first two elements, performs logical `and` on them, and pushes result. |
| \| | Pops first two elements, performs logical `or` on them, and pushes result. |
| $ | Adds label at current location. |
| ? | If second element on stack is not 0, then jump to the label indicated by the first element of stack (indicates the number of label). Also, pop the first element. |
| ! | Pops the first element, performs logical not on it, and pushes result. |
| : | Duplicates the first element. |
| _ | Swaps first two elements. |
| # | Pops first element, converts each of its digits into their UTF-8 values, and pushes these values. Basically, converts interger into string. |
| @ | Pops specified number (by the value of first element) of elements, reads them as digits, and pushes all digits together to form an interger. Basically, converts string to interger. Also pops first element. |
| . | Used as a separator between to integer literals. Pushes an integer when coming directly after it, does nothing otherwise. |
| ; | If used at the beginning of program turns debugging mode on. |
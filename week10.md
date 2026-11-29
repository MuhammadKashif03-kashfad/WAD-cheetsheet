huzaif, anas, kahsif and shahzaib will push here


WAD Cheat Sheet Week 10
Roll no : 3023,3026
1. SELECT    `getElementById('id')` | `querySelector('.c')` (first) | `querySelectorAll('.c')` (NodeList, has `forEach`)
             `getElementsByClassName()` = live HTMLCollection (no `forEach`)

2. CONTENT   `innerHTML` parses tags | `textContent` all raw text | `innerText` visible text (CSS aware)
             `input.value` is always a string

3. LISTEN    `el.addEventListener('click', fn, {once:true})` | `removeEventListener` needs same `fn` reference

4. FLOW      Capture (window → target), then target, then bubble (target → window)
             Default = bubble | 3rd argument `true` = capture

5. TARGET    `e.target` = element actually clicked | `e.currentTarget` = element holding listener

6. STOP      `e.stopPropagation()` halts flow | `stopImmediatePropagation()` also blocks same-element listeners
             `e.preventDefault()` cancels default action (form submit, link)

7. DELEGATE  `ul.addEventListener('click', e => { if (e.target.matches('li')) ... })`
             use `e.target.closest('li')` for nested children; works for items added later

8. DATASET   `<div data-user-id="5">` → `el.dataset.userId` (camelCase, string value)

9. CREATE    `document.createElement('li')` | `li.textContent = 'x'` | `ul.append(li)`
             `appendChild()` | `prepend()` | `remove()` | `setAttribute('id','a')`

10. CLASS     `el.classList.add / remove / toggle / contains / replace('old','new')`

11. CLOSURE  `function counter(){ let c=0; return () => ++c }`
             `const n=counter(); n(); n();` → 1, 2 (c stays private)

12. TRAP      `for (var i=0;i<3;i++) setTimeout(()=>console.log(i))` → 3,3,3
             with `let` → 0,1,2 (each loop gets its own i)

13. REGEX     `/pattern/` = special characters define a pattern
             `\d` = digit (0–9) | `\d{5,8}` = 5–8 digits
             `{n}` exact n | `{n,m}` range | `{n,}` n or more

14. QUANT.    `*` = 0+ | `+` = 1+ | `?` = 0 or 1 (optional)
             `A*B*` = 0+ A followed by 0+ B | `A+B+` = 1+ A followed by 1+ B
             `A?B?` = A & B optional (0 or 1 each)

15. CLASS     `[123abc]` = any ONE char from set | `[0-9]` digits | `[a-z]` lowercase
             `[A-Z]` uppercase | `[a-zA-Z0-9]` letters/digits | `[^0-9]` non-digit

16. DOT       `.` = any single character (except line breaks by default)
             `.b.d.` = any char + b + any char + d + any char
             `^` inside `[]` = NOT | outside `[]` = start of string

17. ANCHOR    `^` = start | `$` = end | `/^pattern$/` = whole string match
             `/^\d{5}$/` = exactly 5 digits

18. ESCAPE    `\` = escape special char | `\.` = literal dot | `\/` = literal slash
             Used to match special characters literally

19. EMAIL     `/^[^@]+@[^@]+(\.[a-zA-Z0-9]+)?$/`
             `[^@]+` = 1+ chars except @ | `@` literal | `\.` literal dot | `?` optional

20. GROUP     `(pattern)` = capture part of match | `$1 / $2 / $3` = captured groups in replace()
             `exec()` returns match + captured groups

21. DATE      `3/11/2026` → `/(\d{1,2})\/(\d{1,2})\/(\d{4})/`
             `$1` month | `$2` day | `$3` year

22. FLAGS     `/pattern/g` = all occurrences | `/pattern/` = first occurrence (match)
             `g` = global | `i` = case-insensitive

23. REGEX     `regex.test(str)` → true/false | `regex.exec(str)` → match + groups
             `test()` checks pattern | `exec()` returns match details

24. STRING    `str.match(regex)` | `replace(regex,new)` | `search(regex)`
             `match()` = matching text | `replace()` = replace matches
             `search()` = first match index | `split()` = array

25. SPLIT     `"a-b-c".split("-")` → `["a","b","c"]`
             `"a1b2".split(/\d/)` → `["a","b"]`



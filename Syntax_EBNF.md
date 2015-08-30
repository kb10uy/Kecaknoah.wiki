# 拡張BNF記法によるKecaknoah構文
```
llbc ::= one of
	'\r\n' 
	'\r'
	'\n'
	';'
llb ::= llbc {llbc}

dec_num ::= /\d+(\.\d+)?/
bin_num ::= /0[Bb][01]+/
oct_num ::= /0[Oo][0-7]+/
hex_num ::= /0[Xx][0-9a-fA-F]+/
tri_num ::= /0[Tt][0-9a-zA-Z]+/
identifer ::= /[a-zA-Z_][a-zA-Z0-9_@]*/
string ::= 略

coresume ::= 'coresume' '(' identifer [',' identifer] ')'
lambda_exp ::= '&' '(' [func_args] ')' '=>' expression
array_exp ::= '[' [values] ']'
factor ::= one of
	dec_num
	bin_num
	oct_num
	hex_num
	tri_num
	string
	lambda_exp
	array_exp
	coresume
	'VARGS'
	'(' expression ')'

nonrecpri_exp ::= factor ('++' | '--')
recpri_exp ::= primary_exp ('(' [values] ')' | '[' [values] ']' | '.' identifer)
primary_exp ::= factor | recpri_exp | nonrecpri_exp
unary_exp ::= ['++' | '--' | '!' | '+' | '--'] primary_exp
binary_exp ::= unary_exp | binary_exp binary_op [llb] unary_exp
assign_exp ::= unary_exp assgn_op [llb] binary_exp
expression ::= binary_exp | assign_exp

binary_op ::= one of
	'+'
	'-'
	'*'
	'/'
	'%'
	'&'
	'|'
	'^'
	'<<'
	'>>'
	'=='
	'!='
	'>'
	'<'
	'>='
	'<='
	'&&'
	'||'

assign_op ::= one of
	'='
	'+='
	'-='
	'*='
	'/='
	'%='
	'&='
	'|='
	'^='
	'<<='
	'>>='
	'||='

func_args ::= identifer {',' [llb] identifer}
values ::= expression {',' [llb] expression}

program ::= {use | class | func}
use ::= 'use' string llb
class ::= 'class' identifer llb {local | func} 'endclass'
local ::= 'local' identifer ['=' expression] {',' identifer ['=' expression]} llb
func ::= 'func' ['(' [func_args] ')'] llb [block] 'endfunc'
block ::= {statement | if_block | case | for_block | while_block | foreach_block}
statement ::= {assign_exp | coroutine_decl | if_line | for_line | while_line | foreach_line | continue | break}
coroutine_decl ::= 'coroutine' identifer '=' expression [':' '(' [values] ')'] {',' identifer '=' expression [':' '(' [values] ')']} llb
if_line ::= 'if' '(' [llb] expression [llb] ')' 'then' statement ['else' statement] llb
if_block ::= 'if' '(' [llb] expression [llb] ')' 'then' llb block {'elif' '(' expression ')' 'then' llb block} ['else' block] 'endif' llb
for_line ::= 'for' [identifer] '(' [llb] values ';' expression [llb] ';' values [llb] ')' statement llb
for_block ::= 'for' [identifer] '(' [llb] values ';' expression [llb] ';' values [llb] ')' llb block 'next' llb
while_line ::= 'while' [identifer] '(' [llb] expression [llb] ')' statement llb
while_block ::= 'while' [identifer] '(' [llb] expression [llb] ')' llb block 'next' llb
foreach_line ::= (in_fe | of_fe) statement
foreach_block ::= (in_fe | of_fe) llb block 'next' llb
in_fe := 'foreach' [identifer] '(' [llb] identifer [llb] 'in' [llb] expression [llb] ')'
in_fe := 'foreach' [identifer] '(' [llb] identifer [llb] 'of' [llb] expression [':' '(' [values] ')'] [llb] ')'
```

演算子の順序はC#に従う。
また、stringのエスケープは\とし、開始・終了は"とする。
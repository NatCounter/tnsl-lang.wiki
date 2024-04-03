This page details the EBNF form of the TNSL programming language, for any interested pl devs.

    binary-digit -> '0' | '1' ;

    octal-digit -> binary-digit | '2' | '3' | '4' | '5' | '6' | '7' ;

    decimal-digit -> octal-digit | '8' | '9' ;

    hex-digit -> decimal-digit | 'a' | 'A' | 'b' | 'B' | 'c' | 'C' | 'd' | 'D' | 'e' | 'E' | 'f' | 'F' ;


    binary-string -> binary-digit {binary-digit} ;

    octal-string -> octal-digit {octal-digit} ;

    decimal-string -> decimal-digit {decimal-digit} ;

    hex-string -> hex-digit {hex-digit} ;

    
    binary-literal -> ("0b" | "0B") binary-string ;

    octal-literal -> ("0o" | "0O") octal-string ;

    hex-literal -> ("0x" | "0X") hex-string ;

    numeric-literal -> binary-literal | octal-literal | hex-literal | decimal-string ;


    character-escape -> '\\' (? any unicode character except 'u' ? | 'u' hex-string) ;

    string-character -> (? any unicode character except '\"' or '\'' ? | character-escape) ;

    character-literal -> '\'' string-character '\'' ;

    string-literal -> '\"' {string-character} '\"' ;


    reserved-character ->
        '`' | '~'
        | '@' | '$'
        | '#'
        | '^' | '&' | '|' | '<' | '>'
        | '/' | '%' | '*' | '-' | '+'
        | '='
        | '(' | ')' | '[' | ']' | '{' | '}'
        | '\\'
        | ',' | ';' | ':'
        | '.'
        | '?'
        | '\'' | '\"' ;

    identifier-starter -> ? any unicode character which is neither whitespace, nor control, nor reserved, nor decimal-digit ? ;

    identifier-character -> ? any unicode character which is neither whitespace, nor control, nor reserved ? ;

    identifier-string -> identifier-starter {identifier-character} ;

    
    literal -> numeric-literal | character-literal | string-literal | "true" | "false" ;

    (* TODO *)

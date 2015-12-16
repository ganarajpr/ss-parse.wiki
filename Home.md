{
  function makeInteger(o) {
    return parseInt(o.join(""), 10);
  }
}

start
  = trigger

star 
  = "*"

starn
    = "*" val:integer { return { type : "starn", value : val }; }  

starupton
    = "*~" val:integer { return { type : "starupton", value : val }; }

starminmax
    = "*(" ws* min:integer ws* "," ws* max:integer ws* ")" { return { type : "minmax", val:{ min: min, max: max } }; }

string
    = str:[a-zA-Z]+ { return { type: "string", val: str.join("")}; }

triggerTokens
    = starn:starn ws* { return starn;}
    / starupton:starupton ws* { return starupton;}
    / starminmax:starminmax ws* { return starminmax;}
    / st:star ws* { return {type : "star", value : "*" }; }
    / string:stringOrDigit ws* { return string;}

stringOrDigit
	= str:[a-zA-Z0-9.,]+ { return { type : "text", val : str.join("") }; }

trigger 
    = "+" ws+ trigs:triggerTokens+ ws* nl* { return trigs;}

integer "integer"
  = digits:[0-9]+ { return makeInteger(digits); }


ws "whitespace" = [ \t]

nl "newline" = [\n\r]
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
  "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>Documentation by YARD 0.8.7.6</title>
    <style type="text/css">
  body {
  padding: 0 20px;
  font-family: "Lucida Sans", "Lucida Grande", Verdana, Arial, sans-serif;
  font-size: 13px;
}
body.frames { padding: 0 5px; }
h1 { font-size: 25px; margin: 1em 0 0.5em; padding-top: 4px; border-top: 1px dotted #d5d5d5; }
h1.noborder { border-top: 0px; margin-top: 0; padding-top: 4px; }
h1.title { margin-bottom: 10px; }
h1.alphaindex { margin-top: 0; font-size: 22px; }
h2 {
  padding: 0;
  padding-bottom: 3px;
  border-bottom: 1px #aaa solid;
  font-size: 1.4em;
  margin: 1.8em 0 0.5em;
}
h2 small { font-weight: normal; font-size: 0.7em; display: block; float: right; }
.clear { clear: both; }
.inline { display: inline; }
.inline p:first-child { display: inline; }
.docstring h1, .docstring h2, .docstring h3, .docstring h4 { padding: 0; border: 0; border-bottom: 1px dotted #bbb; }
.docstring h1 { font-size: 1.2em; }
.docstring h2 { font-size: 1.1em; }
.docstring h3, .docstring h4 { font-size: 1em; border-bottom: 0; padding-top: 10px; }
.summary_desc .object_link, .docstring .object_link { font-family: monospace; }
.rdoc-term { padding-right: 25px; font-weight: bold; }
.rdoc-list p { margin: 0; padding: 0; margin-bottom: 4px; }

/* style for <table> */
#filecontents table, .docstring table { border-collapse: collapse; }
#filecontents table th, #filecontents table td,
.docstring table th, .docstring table td { border: 1px solid #ccc; padding: 8px; padding-right: 17px; }
#filecontents table tr:nth-child(odd),
.docstring table tr:nth-child(odd) { background: #eee; }
#filecontents table tr:nth-child(even),
.docstring table tr:nth-child(even) { background: #fff; }
#filecontents table th, .docstring table th { background: #fff; }

/* style for <ul> */
#filecontents li > p, .docstring li > p { margin: 0px; }
#filecontents ul, .docstring ul { padding-left: 20px; }
/* style for <dl> */
#filecontents dl, .docstring dl { border: 1px solid #ccc; }
#filecontents dt, .docstring dt { background: #ddd; font-weight: bold; padding: 3px 5px; }
#filecontents dd, .docstring dd { padding: 5px 0px; margin-left: 18px; }
#filecontents dd > p, .docstring dd > p { margin: 0px; }

.note {
  color: #222;
  -moz-border-radius: 3px; -webkit-border-radius: 3px;
  background: #e3e4e3; border: 1px solid #d5d5d5; padding: 7px 10px;
  display: block;
}
.note.todo { background: #ffffc5; border-color: #ececaa; }
.note.returns_void { background: #efefef; }
.note.deprecated { background: #ffe5e5; border-color: #e9dada; }
.note.private { background: #ffffc5; border-color: #ececaa; }
.note.title { padding: 1px 5px; font-size: 0.9em; font-family: "Lucida Sans", "Lucida Grande", Verdana, Arial, sans-serif; display: inline; }
.summary_signature + .note.title { margin-left: 7px; }
h1 .note.title { font-size: 0.5em; font-weight: normal; padding: 3px 5px; position: relative; top: -3px; text-transform: capitalize; }
.note.title.constructor { color: #fff; background: #6a98d6; border-color: #6689d6; }
.note.title.writeonly { color: #fff; background: #45a638; border-color: #2da31d; }
.note.title.readonly { color: #fff; background: #6a98d6; border-color: #6689d6; }
.note.title.private { background: #d5d5d5; border-color: #c5c5c5; }
.note.title.not_defined_here { background: transparent; border: none; font-style: italic; }
.discussion .note { margin-top: 6px; }
.discussion .note:first-child { margin-top: 0; }

h3.inherited {
  font-style: italic;
  font-family: "Lucida Sans", "Lucida Grande", Verdana, Arial, sans-serif;
  font-weight: normal;
  padding: 0;
  margin: 0;
  margin-top: 12px;
  margin-bottom: 3px;
  font-size: 13px;
}
p.inherited {
  padding: 0;
  margin: 0;
  margin-left: 25px;
}

#filecontents dl.box, dl.box {
  border: 0;
  width: 520px;
  font-size: 1em;
}
#filecontents dl.box dt, dl.box dt {
  float: left;
  display: block;
  width: 100px;
  margin: 0;
  text-align: right;
  font-weight: bold;
  background: transparent;
  border: 1px solid #aaa;
  border-width: 1px 0px 0px 1px;
  padding: 6px 0;
  padding-right: 10px;
}
#filecontents dl.box dd, dl.box dd {
  float: left;
  display: block;
  width: 380px;
  margin: 0;
  padding: 6px 0;
  padding-right: 20px;
  border: 1px solid #aaa;
  border-width: 1px 1px 0 0;
}
#filecontents dl.box .last, dl.box .last {
  border-bottom: 1px solid #aaa;
}
#filecontents dl.box .r1, dl.box .r1 { background: #eee; }

ul.toplevel { list-style: none; padding-left: 0; font-size: 1.1em; }
.index_inline_list { padding-left: 0; font-size: 1.1em; }
.index_inline_list li { list-style: none; display: inline; padding: 7px 12px; line-height: 35px; }

dl.constants { margin-left: 40px; }
dl.constants dt { font-weight: bold; font-size: 1.1em; margin-bottom: 5px; }
dl.constants dd { width: 75%; white-space: pre; font-family: monospace; margin-bottom: 18px; }

.summary_desc { margin-left: 32px; display: block; font-family: sans-serif; }
.summary_desc tt { font-size: 0.9em; }
dl.constants .note { padding: 2px 6px; padding-right: 12px; margin-top: 6px; }
dl.constants .docstring { margin-left: 32px; font-size: 0.9em; font-weight: normal; }
dl.constants .tags { padding-left: 32px; font-size: 0.9em; line-height: 0.8em; }
dl.constants .discussion *:first-child { margin-top: 0; }
dl.constants .discussion *:last-child { margin-bottom: 0; }

.method_details { border-top: 1px dotted #aaa; margin-top: 15px; padding-top: 0; }
.method_details.first { border: 0; }
p.signature, h3.signature {
  font-size: 1.1em; font-weight: normal; font-family: Monaco, Consolas, Courier, monospace;
  padding: 6px 10px; margin-top: 18px;
  background: #e5e8ff; border: 1px solid #d8d8e5; -moz-border-radius: 3px; -webkit-border-radius: 3px;
}
p.signature tt,
h3.signature tt { font-family: Monaco, Consolas, Courier, monospace; }
p.signature .overload,
h3.signature .overload { display: block; }
p.signature .extras,
h3.signature .extras { font-weight: normal; font-family: sans-serif; color: #444; font-size: 1em; }
p.signature .not_defined_here,
h3.signature .not_defined_here,
p.signature .aliases,
h3.signature .aliases { display: block; font-weight: normal; font-size: 0.9em; font-family: sans-serif; margin-top: 0px; color: #555; }
p.signature .aliases .names,
h3.signature .aliases .names { font-family: Monaco, Consolas, Courier, monospace; font-weight: bold; color: #000; font-size: 1.2em; }

.tags .tag_title { font-size: 1em; margin-bottom: 0; font-weight: bold; }
.tags ul { margin-top: 5px; padding-left: 30px; list-style: square; }
.tags ul li { margin-bottom: 3px; }
.tags ul .name { font-family: monospace; font-weight: bold; }
.tags ul .note { padding: 3px 6px; }
.tags { margin-bottom: 12px; }

.tags .examples .tag_title { margin-bottom: 10px; font-weight: bold; }
.tags .examples .inline p { padding: 0; margin: 0; margin-left: 15px; font-weight: bold; font-size: 0.9em; }

.tags .overload .overload_item { list-style: none; margin-bottom: 25px; }
.tags .overload .overload_item .signature {
  padding: 2px 8px;
  background: #e5e8ff; border: 1px solid #d8d8e5; -moz-border-radius: 3px; -webkit-border-radius: 3px;
}
.tags .overload .signature { margin-left: -15px; font-family: monospace; display: block; font-size: 1.1em; }
.tags .overload .docstring { margin-top: 15px; }

.defines { display: none; }

#method_missing_details .notice.this { position: relative; top: -8px; color: #888; padding: 0; margin: 0; }

.showSource { font-size: 0.9em; }
.showSource a:link, .showSource a:visited { text-decoration: none; color: #666; }

#content a:link, #content a:visited { text-decoration: none; color: #05a; }
#content a:hover { background: #ffffa5; }
div.docstring, p.docstring { margin-right: 6em; }

ul.summary {
  list-style: none;
  font-family: monospace;
  font-size: 1em;
  line-height: 1.5em;
}
ul.summary a:link, ul.summary a:visited {
  text-decoration: none; font-size: 1.1em;
}
ul.summary li { margin-bottom: 5px; }
.summary .summary_signature {
  padding: 1px 10px;
  background: #eaeaff; border: 1px solid #dfdfe5;
  -moz-border-radius: 3px; -webkit-border-radius: 3px;
}
.summary_signature:hover { background: #eeeeff; cursor: pointer; }
ul.summary.compact li { display: inline-block; margin: 0px 5px 0px 0px; line-height: 2.6em;}
ul.summary.compact .summary_signature { padding: 5px 7px; padding-right: 4px; }
#content .summary_signature:hover a:link,
#content .summary_signature:hover a:visited {
  background: transparent;
  color: #48f;
}

p.inherited a { font-family: monospace; font-size: 0.9em; }
p.inherited { word-spacing: 5px; font-size: 1.2em; }

p.children { font-size: 1.2em; }
p.children a { font-size: 0.9em; }
p.children strong { font-size: 0.8em; }
p.children strong.modules { padding-left: 5px; }

ul.fullTree { display: none; padding-left: 0; list-style: none; margin-left: 0; margin-bottom: 10px; }
ul.fullTree ul { margin-left: 0; padding-left: 0; list-style: none; }
ul.fullTree li { text-align: center; padding-top: 18px; padding-bottom: 12px; background: url(data:image/gif;base64,iVBORw0KGgoAAAANSUhEUgAAAAoAAAAKCAYAAACNMs+9AAAACXBIWXMAAAsTAAALEwEAmpwYAAAKT2lDQ1BQaG90b3Nob3AgSUNDIHByb2ZpbGUAAHjanVNnVFPpFj333vRCS4iAlEtvUhUIIFJCi4AUkSYqIQkQSoghodkVUcERRUUEG8igiAOOjoCMFVEsDIoK2AfkIaKOg6OIisr74Xuja9a89+bN/rXXPues852zzwfACAyWSDNRNYAMqUIeEeCDx8TG4eQuQIEKJHAAEAizZCFz/SMBAPh+PDwrIsAHvgABeNMLCADATZvAMByH/w/qQplcAYCEAcB0kThLCIAUAEB6jkKmAEBGAYCdmCZTAKAEAGDLY2LjAFAtAGAnf+bTAICd+Jl7AQBblCEVAaCRACATZYhEAGg7AKzPVopFAFgwABRmS8Q5ANgtADBJV2ZIALC3AMDOEAuyAAgMADBRiIUpAAR7AGDIIyN4AISZABRG8lc88SuuEOcqAAB4mbI8uSQ5RYFbCC1xB1dXLh4ozkkXKxQ2YQJhmkAuwnmZGTKBNA/g88wAAKCRFRHgg/P9eM4Ors7ONo62Dl8t6r8G/yJiYuP+5c+rcEAAAOF0ftH+LC+zGoA7BoBt/qIl7gRoXgugdfeLZrIPQLUAoOnaV/Nw+H48PEWhkLnZ2eXk5NhKxEJbYcpXff5nwl/AV/1s+X48/Pf14L7iJIEyXYFHBPjgwsz0TKUcz5IJhGLc5o9H/LcL//wd0yLESWK5WCoU41EScY5EmozzMqUiiUKSKcUl0v9k4t8s+wM+3zUAsGo+AXuRLahdYwP2SycQWHTA4vcAAPK7b8HUKAgDgGiD4c93/+8//UegJQCAZkmScQAAXkQkLlTKsz/HCAAARKCBKrBBG/TBGCzABhzBBdzBC/xgNoRCJMTCQhBCCmSAHHJgKayCQiiGzbAdKmAv1EAdNMBRaIaTcA4uwlW4Dj1wD/phCJ7BKLyBCQRByAgTYSHaiAFiilgjjggXmYX4IcFIBBKLJCDJiBRRIkuRNUgxUopUIFVIHfI9cgI5h1xGupE7yAAygvyGvEcxlIGyUT3UDLVDuag3GoRGogvQZHQxmo8WoJvQcrQaPYw2oefQq2gP2o8+Q8cwwOgYBzPEbDAuxsNCsTgsCZNjy7EirAyrxhqwVqwDu4n1Y8+xdwQSgUXACTYEd0IgYR5BSFhMWE7YSKggHCQ0EdoJNwkDhFHCJyKTqEu0JroR+cQYYjIxh1hILCPWEo8TLxB7iEPENyQSiUMyJ7mQAkmxpFTSEtJG0m5SI+ksqZs0SBojk8naZGuyBzmULCAryIXkneTD5DPkG+Qh8lsKnWJAcaT4U+IoUspqShnlEOU05QZlmDJBVaOaUt2ooVQRNY9aQq2htlKvUYeoEzR1mjnNgxZJS6WtopXTGmgXaPdpr+h0uhHdlR5Ol9BX0svpR+iX6AP0dwwNhhWDx4hnKBmbGAcYZxl3GK+YTKYZ04sZx1QwNzHrmOeZD5lvVVgqtip8FZHKCpVKlSaVGyovVKmqpqreqgtV81XLVI+pXlN9rkZVM1PjqQnUlqtVqp1Q61MbU2epO6iHqmeob1Q/pH5Z/YkGWcNMw09DpFGgsV/jvMYgC2MZs3gsIWsNq4Z1gTXEJrHN2Xx2KruY/R27iz2qqaE5QzNKM1ezUvOUZj8H45hx+Jx0TgnnKKeX836K3hTvKeIpG6Y0TLkxZVxrqpaXllirSKtRq0frvTau7aedpr1Fu1n7gQ5Bx0onXCdHZ4/OBZ3nU9lT3acKpxZNPTr1ri6qa6UbobtEd79up+6Ynr5egJ5Mb6feeb3n+hx9L/1U/W36p/VHDFgGswwkBtsMzhg8xTVxbzwdL8fb8VFDXcNAQ6VhlWGX4YSRudE8o9VGjUYPjGnGXOMk423GbcajJgYmISZLTepN7ppSTbmmKaY7TDtMx83MzaLN1pk1mz0x1zLnm+eb15vft2BaeFostqi2uGVJsuRaplnutrxuhVo5WaVYVVpds0atna0l1rutu6cRp7lOk06rntZnw7Dxtsm2qbcZsOXYBtuutm22fWFnYhdnt8Wuw+6TvZN9un2N/T0HDYfZDqsdWh1+c7RyFDpWOt6azpzuP33F9JbpL2dYzxDP2DPjthPLKcRpnVOb00dnF2e5c4PziIuJS4LLLpc+Lpsbxt3IveRKdPVxXeF60vWdm7Obwu2o26/uNu5p7ofcn8w0nymeWTNz0MPIQ+BR5dE/C5+VMGvfrH5PQ0+BZ7XnIy9jL5FXrdewt6V3qvdh7xc+9j5yn+M+4zw33jLeWV/MN8C3yLfLT8Nvnl+F30N/I/9k/3r/0QCngCUBZwOJgUGBWwL7+Hp8Ib+OPzrbZfay2e1BjKC5QRVBj4KtguXBrSFoyOyQrSH355jOkc5pDoVQfujW0Adh5mGLw34MJ4WHhVeGP45wiFga0TGXNXfR3ENz30T6RJZE3ptnMU85ry1KNSo+qi5qPNo3ujS6P8YuZlnM1VidWElsSxw5LiquNm5svt/87fOH4p3iC+N7F5gvyF1weaHOwvSFpxapLhIsOpZATIhOOJTwQRAqqBaMJfITdyWOCnnCHcJnIi/RNtGI2ENcKh5O8kgqTXqS7JG8NXkkxTOlLOW5hCepkLxMDUzdmzqeFpp2IG0yPTq9MYOSkZBxQqohTZO2Z+pn5mZ2y6xlhbL+xW6Lty8elQfJa7OQrAVZLQq2QqboVFoo1yoHsmdlV2a/zYnKOZarnivN7cyzytuQN5zvn//tEsIS4ZK2pYZLVy0dWOa9rGo5sjxxedsK4xUFK4ZWBqw8uIq2Km3VT6vtV5eufr0mek1rgV7ByoLBtQFr6wtVCuWFfevc1+1dT1gvWd+1YfqGnRs+FYmKrhTbF5cVf9go3HjlG4dvyr+Z3JS0qavEuWTPZtJm6ebeLZ5bDpaql+aXDm4N2dq0Dd9WtO319kXbL5fNKNu7g7ZDuaO/PLi8ZafJzs07P1SkVPRU+lQ27tLdtWHX+G7R7ht7vPY07NXbW7z3/T7JvttVAVVN1WbVZftJ+7P3P66Jqun4lvttXa1ObXHtxwPSA/0HIw6217nU1R3SPVRSj9Yr60cOxx++/p3vdy0NNg1VjZzG4iNwRHnk6fcJ3/ceDTradox7rOEH0x92HWcdL2pCmvKaRptTmvtbYlu6T8w+0dbq3nr8R9sfD5w0PFl5SvNUyWna6YLTk2fyz4ydlZ19fi753GDborZ752PO32oPb++6EHTh0kX/i+c7vDvOXPK4dPKy2+UTV7hXmq86X23qdOo8/pPTT8e7nLuarrlca7nuer21e2b36RueN87d9L158Rb/1tWeOT3dvfN6b/fF9/XfFt1+cif9zsu72Xcn7q28T7xf9EDtQdlD3YfVP1v+3Njv3H9qwHeg89HcR/cGhYPP/pH1jw9DBY+Zj8uGDYbrnjg+OTniP3L96fynQ89kzyaeF/6i/suuFxYvfvjV69fO0ZjRoZfyl5O/bXyl/erA6xmv28bCxh6+yXgzMV70VvvtwXfcdx3vo98PT+R8IH8o/2j5sfVT0Kf7kxmTk/8EA5jz/GMzLdsAAAAgY0hSTQAAeiUAAICDAAD5/wAAgOkAAHUwAADqYAAAOpgAABdvkl/FRgAAAHtJREFUeNqMzrEJAkEURdGzuhgZbSoYWcAWoBVsB4JgZAGmphsZCZYzTQgWNCYrDN9RvMmHx+X916SUBFbo8CzD1idXrLErw1mQttgXtyrOcQ/Ny5p4Qh+2XqLYYazsPWNTiuMkRxa4vcV+evuNAUOLIx5+c2hyzv7hNQC67Q+/HHmlEwAAAABJRU5ErkJggg==) no-repeat top center; }
ul.fullTree li:first-child { padding-top: 0; background: transparent; }
ul.fullTree li:last-child { padding-bottom: 0; }
.showAll ul.fullTree { display: block; }
.showAll .inheritName { display: none; }

#search { position: absolute; right: 14px; top: 0px; }
#search a:link, #search a:visited {
  display: block; float: left; margin-right: 4px;
  padding: 8px 10px; text-decoration: none; color: #05a;
  border: 1px solid #d8d8e5;
  -moz-border-radius-bottomleft: 3px; -moz-border-radius-bottomright: 3px;
  -webkit-border-bottom-left-radius: 3px; -webkit-border-bottom-right-radius: 3px;
  background: #eaf0ff;
  -webkit-box-shadow: -1px 1px 3px #ddd;
}
#search a:hover { background: #f5faff; color: #06b; }
#search a.active {
  background: #568; padding-bottom: 20px; color: #fff; border: 1px solid #457;
  -moz-border-radius-topleft: 5px; -moz-border-radius-topright: 5px;
  -webkit-border-top-left-radius: 5px; -webkit-border-top-right-radius: 5px;
}
#search a.inactive { color: #999; }
.frames #search { display: none; }
.inheritanceTree, .toggleDefines { float: right; }

#menu { font-size: 1.3em; color: #bbb; top: -5px; position: relative; }
#menu .title, #menu a { font-size: 0.7em; }
#menu .title a { font-size: 1em; }
#menu .title { color: #555; }
#menu a:link, #menu a:visited { color: #333; text-decoration: none; border-bottom: 1px dotted #bbd; }
#menu a:hover { color: #05a; }
#menu .noframes { display: inline; }
.frames #menu .noframes { display: inline; float: right; }

#footer { margin-top: 15px; border-top: 1px solid #ccc; text-align: center; padding: 7px 0; color: #999; }
#footer a:link, #footer a:visited { color: #444; text-decoration: none; border-bottom: 1px dotted #bbd; }
#footer a:hover { color: #05a; }

#listing ul.alpha { font-size: 1.1em; }
#listing ul.alpha { margin: 0; padding: 0; padding-bottom: 10px; list-style: none; }
#listing ul.alpha li.letter { font-size: 1.4em; padding-bottom: 10px; }
#listing ul.alpha ul { margin: 0; padding-left: 15px; }
#listing ul small { color: #666; font-size: 0.7em; }

li.r1 { background: #f0f0f0; }
li.r2 { background: #fafafa; }

#search_frame {
  z-index: 9999;
  background: #fff;
  display: none;
  position: absolute;
  top: 36px;
  right: 18px;
  width: 500px;
  height: 80%;
  overflow-y: scroll;
  border: 1px solid #999;
  border-collapse: collapse;
  -webkit-box-shadow: -7px 5px 25px #aaa;
  -moz-box-shadow: -7px 5px 25px #aaa;
  -moz-border-radius: 2px;
  -webkit-border-radius: 2px;
}

#content ul.summary li.deprecated .summary_signature a:link,
#content ul.summary li.deprecated .summary_signature a:visited { text-decoration: line-through; font-style: italic; }

#toc {
  padding: 20px; padding-right: 30px; border: 1px solid #ddd; float: right; background: #fff; margin-left: 20px; margin-bottom: 20px;
  max-width: 300px;
  -webkit-box-shadow: -2px 2px 6px #bbb;
  -moz-box-shadow: -2px 2px 6px #bbb;
  z-index: 5000;
  position: relative;
  overflow-x: auto;
}
#toc.nofloat { float: none; max-width: none; border: none; padding: 0; margin: 20px 0; -webkit-box-shadow: none; -moz-box-shadow: none; }
#toc.nofloat.hidden { padding: 0; background: 0; margin-bottom: 5px; }
#toc .title { margin: 0; }
#toc ol { padding-left: 1.8em; }
#toc li { font-size: 1.1em; line-height: 1.7em; }
#toc > ol > li { font-size: 1.1em; font-weight: bold; }
#toc ol > ol { font-size: 0.9em; }
#toc ol ol > ol { padding-left: 2.3em; }
#toc ol + li { margin-top: 0.3em; }
#toc.hidden { padding: 10px; background: #f6f6f6; -webkit-box-shadow: none; -moz-box-shadow: none; }
#filecontents h1 + #toc.nofloat { margin-top: 0; }

/* syntax highlighting */
.source_code { display: none; padding: 3px 8px; border-left: 8px solid #ddd; margin-top: 5px; }
#filecontents pre.code, .docstring pre.code, .source_code pre { font-family: monospace; }
#filecontents pre.code, .docstring pre.code { display: block; }
.source_code .lines { padding-right: 12px; color: #555; text-align: right; }
#filecontents pre.code, .docstring pre.code,
.tags pre.example { padding: 5px 12px; margin-top: 4px; border: 1px solid #eef; background: #f5f5ff; }
pre.code { color: #000; }
pre.code .info.file { color: #555; }
pre.code .val { color: #036A07; }
pre.code .tstring_content,
pre.code .heredoc_beg, pre.code .heredoc_end,
pre.code .qwords_beg, pre.code .qwords_end,
pre.code .tstring, pre.code .dstring { color: #036A07; }
pre.code .fid, pre.code .rubyid_new, pre.code .rubyid_to_s,
pre.code .rubyid_to_sym, pre.code .rubyid_to_f,
pre.code .dot + pre.code .id,
pre.code .rubyid_to_i pre.code .rubyid_each { color: #0085FF; }
pre.code .comment { color: #0066FF; }
pre.code .const, pre.code .constant { color: #585CF6; }
pre.code .label,
pre.code .symbol { color: #C5060B; }
pre.code .kw,
pre.code .rubyid_require,
pre.code .rubyid_extend,
pre.code .rubyid_include { color: #0000FF; }
pre.code .ivar { color: #318495; }
pre.code .gvar,
pre.code .rubyid_backref,
pre.code .rubyid_nth_ref { color: #6D79DE; }
pre.code .regexp, .dregexp { color: #036A07; }
pre.code a { border-bottom: 1px dotted #bbf; }

/* Override this file with custom rules */
</style>
<script type="text/javascript" charset="utf-8">
  /*! jQuery v1.7.1 jquery.com | jquery.org/license */
(function(a,b){function cy(a){return f.isWindow(a)?a:a.nodeType===9?a.defaultView||a.parentWindow:!1}function cv(a){if(!ck[a]){var b=c.body,d=f("<"+a+">").appendTo(b),e=d.css("display");d.remove();if(e==="none"||e===""){cl||(cl=c.createElement("iframe"),cl.frameBorder=cl.width=cl.height=0),b.appendChild(cl);if(!cm||!cl.createElement)cm=(cl.contentWindow||cl.contentDocument).document,cm.write((c.compatMode==="CSS1Compat"?"<!doctype html>":"")+"<html><body>"),cm.close();d=cm.createElement(a),cm.body.appendChild(d),e=f.css(d,"display"),b.removeChild(cl)}ck[a]=e}return ck[a]}function cu(a,b){var c={};f.each(cq.concat.apply([],cq.slice(0,b)),function(){c[this]=a});return c}function ct(){cr=b}function cs(){setTimeout(ct,0);return cr=f.now()}function cj(){try{return new a.ActiveXObject("Microsoft.XMLHTTP")}catch(b){}}function ci(){try{return new a.XMLHttpRequest}catch(b){}}function cc(a,c){a.dataFilter&&(c=a.dataFilter(c,a.dataType));var d=a.dataTypes,e={},g,h,i=d.length,j,k=d[0],l,m,n,o,p;for(g=1;g<i;g++){if(g===1)for(h in a.converters)typeof h=="string"&&(e[h.toLowerCase()]=a.converters[h]);l=k,k=d[g];if(k==="*")k=l;else if(l!=="*"&&l!==k){m=l+" "+k,n=e[m]||e["* "+k];if(!n){p=b;for(o in e){j=o.split(" ");if(j[0]===l||j[0]==="*"){p=e[j[1]+" "+k];if(p){o=e[o],o===!0?n=p:p===!0&&(n=o);break}}}}!n&&!p&&f.error("No conversion from "+m.replace(" "," to ")),n!==!0&&(c=n?n(c):p(o(c)))}}return c}function cb(a,c,d){var e=a.contents,f=a.dataTypes,g=a.responseFields,h,i,j,k;for(i in g)i in d&&(c[g[i]]=d[i]);while(f[0]==="*")f.shift(),h===b&&(h=a.mimeType||c.getResponseHeader("content-type"));if(h)for(i in e)if(e[i]&&e[i].test(h)){f.unshift(i);break}if(f[0]in d)j=f[0];else{for(i in d){if(!f[0]||a.converters[i+" "+f[0]]){j=i;break}k||(k=i)}j=j||k}if(j){j!==f[0]&&f.unshift(j);return d[j]}}function ca(a,b,c,d){if(f.isArray(b))f.each(b,function(b,e){c||bE.test(a)?d(a,e):ca(a+"["+(typeof e=="object"||f.isArray(e)?b:"")+"]",e,c,d)});else if(!c&&b!=null&&typeof b=="object")for(var e in b)ca(a+"["+e+"]",b[e],c,d);else d(a,b)}function b_(a,c){var d,e,g=f.ajaxSettings.flatOptions||{};for(d in c)c[d]!==b&&((g[d]?a:e||(e={}))[d]=c[d]);e&&f.extend(!0,a,e)}function b$(a,c,d,e,f,g){f=f||c.dataTypes[0],g=g||{},g[f]=!0;var h=a[f],i=0,j=h?h.length:0,k=a===bT,l;for(;i<j&&(k||!l);i++)l=h[i](c,d,e),typeof l=="string"&&(!k||g[l]?l=b:(c.dataTypes.unshift(l),l=b$(a,c,d,e,l,g)));(k||!l)&&!g["*"]&&(l=b$(a,c,d,e,"*",g));return l}function bZ(a){return function(b,c){typeof b!="string"&&(c=b,b="*");if(f.isFunction(c)){var d=b.toLowerCase().split(bP),e=0,g=d.length,h,i,j;for(;e<g;e++)h=d[e],j=/^\+/.test(h),j&&(h=h.substr(1)||"*"),i=a[h]=a[h]||[],i[j?"unshift":"push"](c)}}}function bC(a,b,c){var d=b==="width"?a.offsetWidth:a.offsetHeight,e=b==="width"?bx:by,g=0,h=e.length;if(d>0){if(c!=="border")for(;g<h;g++)c||(d-=parseFloat(f.css(a,"padding"+e[g]))||0),c==="margin"?d+=parseFloat(f.css(a,c+e[g]))||0:d-=parseFloat(f.css(a,"border"+e[g]+"Width"))||0;return d+"px"}d=bz(a,b,b);if(d<0||d==null)d=a.style[b]||0;d=parseFloat(d)||0;if(c)for(;g<h;g++)d+=parseFloat(f.css(a,"padding"+e[g]))||0,c!=="padding"&&(d+=parseFloat(f.css(a,"border"+e[g]+"Width"))||0),c==="margin"&&(d+=parseFloat(f.css(a,c+e[g]))||0);return d+"px"}function bp(a,b){b.src?f.ajax({url:b.src,async:!1,dataType:"script"}):f.globalEval((b.text||b.textContent||b.innerHTML||"").replace(bf,"/*$0*/")),b.parentNode&&b.parentNode.removeChild(b)}function bo(a){var b=c.createElement("div");bh.appendChild(b),b.innerHTML=a.outerHTML;return b.firstChild}function bn(a){var b=(a.nodeName||"").toLowerCase();b==="input"?bm(a):b!=="script"&&typeof a.getElementsByTagName!="undefined"&&f.grep(a.getElementsByTagName("input"),bm)}function bm(a){if(a.type==="checkbox"||a.type==="radio")a.defaultChecked=a.checked}function bl(a){return typeof a.getElementsByTagName!="undefined"?a.getElementsByTagName("*"):typeof a.querySelectorAll!="undefined"?a.querySelectorAll("*"):[]}function bk(a,b){var c;if(b.nodeType===1){b.clearAttributes&&b.clearAttributes(),b.mergeAttributes&&b.mergeAttributes(a),c=b.nodeName.toLowerCase();if(c==="object")b.outerHTML=a.outerHTML;else if(c!=="input"||a.type!=="checkbox"&&a.type!=="radio"){if(c==="option")b.selected=a.defaultSelected;else if(c==="input"||c==="textarea")b.defaultValue=a.defaultValue}else a.checked&&(b.defaultChecked=b.checked=a.checked),b.value!==a.value&&(b.value=a.value);b.removeAttribute(f.expando)}}function bj(a,b){if(b.nodeType===1&&!!f.hasData(a)){var c,d,e,g=f._data(a),h=f._data(b,g),i=g.events;if(i){delete h.handle,h.events={};for(c in i)for(d=0,e=i[c].length;d<e;d++)f.event.add(b,c+(i[c][d].namespace?".":"")+i[c][d].namespace,i[c][d],i[c][d].data)}h.data&&(h.data=f.extend({},h.data))}}function bi(a,b){return f.nodeName(a,"table")?a.getElementsByTagName("tbody")[0]||a.appendChild(a.ownerDocument.createElement("tbody")):a}function U(a){var b=V.split("|"),c=a.createDocumentFragment();if(c.createElement)while(b.length)c.createElement(b.pop());return c}function T(a,b,c){b=b||0;if(f.isFunction(b))return f.grep(a,function(a,d){var e=!!b.call(a,d,a);return e===c});if(b.nodeType)return f.grep(a,function(a,d){return a===b===c});if(typeof b=="string"){var d=f.grep(a,function(a){return a.nodeType===1});if(O.test(b))return f.filter(b,d,!c);b=f.filter(b,d)}return f.grep(a,function(a,d){return f.inArray(a,b)>=0===c})}function S(a){return!a||!a.parentNode||a.parentNode.nodeType===11}function K(){return!0}function J(){return!1}function n(a,b,c){var d=b+"defer",e=b+"queue",g=b+"mark",h=f._data(a,d);h&&(c==="queue"||!f._data(a,e))&&(c==="mark"||!f._data(a,g))&&setTimeout(function(){!f._data(a,e)&&!f._data(a,g)&&(f.removeData(a,d,!0),h.fire())},0)}function m(a){for(var b in a){if(b==="data"&&f.isEmptyObject(a[b]))continue;if(b!=="toJSON")return!1}return!0}function l(a,c,d){if(d===b&&a.nodeType===1){var e="data-"+c.replace(k,"-$1").toLowerCase();d=a.getAttribute(e);if(typeof d=="string"){try{d=d==="true"?!0:d==="false"?!1:d==="null"?null:f.isNumeric(d)?parseFloat(d):j.test(d)?f.parseJSON(d):d}catch(g){}f.data(a,c,d)}else d=b}return d}function h(a){var b=g[a]={},c,d;a=a.split(/\s+/);for(c=0,d=a.length;c<d;c++)b[a[c]]=!0;return b}var c=a.document,d=a.navigator,e=a.location,f=function(){function J(){if(!e.isReady){try{c.documentElement.doScroll("left")}catch(a){setTimeout(J,1);return}e.ready()}}var e=function(a,b){return new e.fn.init(a,b,h)},f=a.jQuery,g=a.$,h,i=/^(?:[^#<]*(<[\w\W]+>)[^>]*$|#([\w\-]*)$)/,j=/\S/,k=/^\s+/,l=/\s+$/,m=/^<(\w+)\s*\/?>(?:<\/\1>)?$/,n=/^[\],:{}\s]*$/,o=/\\(?:["\\\/bfnrt]|u[0-9a-fA-F]{4})/g,p=/"[^"\\\n\r]*"|true|false|null|-?\d+(?:\.\d*)?(?:[eE][+\-]?\d+)?/g,q=/(?:^|:|,)(?:\s*\[)+/g,r=/(webkit)[ \/]([\w.]+)/,s=/(opera)(?:.*version)?[ \/]([\w.]+)/,t=/(msie) ([\w.]+)/,u=/(mozilla)(?:.*? rv:([\w.]+))?/,v=/-([a-z]|[0-9])/ig,w=/^-ms-/,x=function(a,b){return(b+"").toUpperCase()},y=d.userAgent,z,A,B,C=Object.prototype.toString,D=Object.prototype.hasOwnProperty,E=Array.prototype.push,F=Array.prototype.slice,G=String.prototype.trim,H=Array.prototype.indexOf,I={};e.fn=e.prototype={constructor:e,init:function(a,d,f){var g,h,j,k;if(!a)return this;if(a.nodeType){this.context=this[0]=a,this.length=1;return this}if(a==="body"&&!d&&c.body){this.context=c,this[0]=c.body,this.selector=a,this.length=1;return this}if(typeof a=="string"){a.charAt(0)!=="<"||a.charAt(a.length-1)!==">"||a.length<3?g=i.exec(a):g=[null,a,null];if(g&&(g[1]||!d)){if(g[1]){d=d instanceof e?d[0]:d,k=d?d.ownerDocument||d:c,j=m.exec(a),j?e.isPlainObject(d)?(a=[c.createElement(j[1])],e.fn.attr.call(a,d,!0)):a=[k.createElement(j[1])]:(j=e.buildFragment([g[1]],[k]),a=(j.cacheable?e.clone(j.fragment):j.fragment).childNodes);return e.merge(this,a)}h=c.getElementById(g[2]);if(h&&h.parentNode){if(h.id!==g[2])return f.find(a);this.length=1,this[0]=h}this.context=c,this.selector=a;return this}return!d||d.jquery?(d||f).find(a):this.constructor(d).find(a)}if(e.isFunction(a))return f.ready(a);a.selector!==b&&(this.selector=a.selector,this.context=a.context);return e.makeArray(a,this)},selector:"",jquery:"1.7.1",length:0,size:function(){return this.length},toArray:function(){return F.call(this,0)},get:function(a){return a==null?this.toArray():a<0?this[this.length+a]:this[a]},pushStack:function(a,b,c){var d=this.constructor();e.isArray(a)?E.apply(d,a):e.merge(d,a),d.prevObject=this,d.context=this.context,b==="find"?d.selector=this.selector+(this.selector?" ":"")+c:b&&(d.selector=this.selector+"."+b+"("+c+")");return d},each:function(a,b){return e.each(this,a,b)},ready:function(a){e.bindReady(),A.add(a);return this},eq:function(a){a=+a;return a===-1?this.slice(a):this.slice(a,a+1)},first:function(){return this.eq(0)},last:function(){return this.eq(-1)},slice:function(){return this.pushStack(F.apply(this,arguments),"slice",F.call(arguments).join(","))},map:function(a){return this.pushStack(e.map(this,function(b,c){return a.call(b,c,b)}))},end:function(){return this.prevObject||this.constructor(null)},push:E,sort:[].sort,splice:[].splice},e.fn.init.prototype=e.fn,e.extend=e.fn.extend=function(){var a,c,d,f,g,h,i=arguments[0]||{},j=1,k=arguments.length,l=!1;typeof i=="boolean"&&(l=i,i=arguments[1]||{},j=2),typeof i!="object"&&!e.isFunction(i)&&(i={}),k===j&&(i=this,--j);for(;j<k;j++)if((a=arguments[j])!=null)for(c in a){d=i[c],f=a[c];if(i===f)continue;l&&f&&(e.isPlainObject(f)||(g=e.isArray(f)))?(g?(g=!1,h=d&&e.isArray(d)?d:[]):h=d&&e.isPlainObject(d)?d:{},i[c]=e.extend(l,h,f)):f!==b&&(i[c]=f)}return i},e.extend({noConflict:function(b){a.$===e&&(a.$=g),b&&a.jQuery===e&&(a.jQuery=f);return e},isReady:!1,readyWait:1,holdReady:function(a){a?e.readyWait++:e.ready(!0)},ready:function(a){if(a===!0&&!--e.readyWait||a!==!0&&!e.isReady){if(!c.body)return setTimeout(e.ready,1);e.isReady=!0;if(a!==!0&&--e.readyWait>0)return;A.fireWith(c,[e]),e.fn.trigger&&e(c).trigger("ready").off("ready")}},bindReady:function(){if(!A){A=e.Callbacks("once memory");if(c.readyState==="complete")return setTimeout(e.ready,1);if(c.addEventListener)c.addEventListener("DOMContentLoaded",B,!1),a.addEventListener("load",e.ready,!1);else if(c.attachEvent){c.attachEvent("onreadystatechange",B),a.attachEvent("onload",e.ready);var b=!1;try{b=a.frameElement==null}catch(d){}c.documentElement.doScroll&&b&&J()}}},isFunction:function(a){return e.type(a)==="function"},isArray:Array.isArray||function(a){return e.type(a)==="array"},isWindow:function(a){return a&&typeof a=="object"&&"setInterval"in a},isNumeric:function(a){return!isNaN(parseFloat(a))&&isFinite(a)},type:function(a){return a==null?String(a):I[C.call(a)]||"object"},isPlainObject:function(a){if(!a||e.type(a)!=="object"||a.nodeType||e.isWindow(a))return!1;try{if(a.constructor&&!D.call(a,"constructor")&&!D.call(a.constructor.prototype,"isPrototypeOf"))return!1}catch(c){return!1}var d;for(d in a);return d===b||D.call(a,d)},isEmptyObject:function(a){for(var b in a)return!1;return!0},error:function(a){throw new Error(a)},parseJSON:function(b){if(typeof b!="string"||!b)return null;b=e.trim(b);if(a.JSON&&a.JSON.parse)return a.JSON.parse(b);if(n.test(b.replace(o,"@").replace(p,"]").replace(q,"")))return(new Function("return "+b))();e.error("Invalid JSON: "+b)},parseXML:function(c){var d,f;try{a.DOMParser?(f=new DOMParser,d=f.parseFromString(c,"text/xml")):(d=new ActiveXObject("Microsoft.XMLDOM"),d.async="false",d.loadXML(c))}catch(g){d=b}(!d||!d.documentElement||d.getElementsByTagName("parsererror").length)&&e.error("Invalid XML: "+c);return d},noop:function(){},globalEval:function(b){b&&j.test(b)&&(a.execScript||function(b){a.eval.call(a,b)})(b)},camelCase:function(a){return a.replace(w,"ms-").replace(v,x)},nodeName:function(a,b){return a.nodeName&&a.nodeName.toUpperCase()===b.toUpperCase()},each:function(a,c,d){var f,g=0,h=a.length,i=h===b||e.isFunction(a);if(d){if(i){for(f in a)if(c.apply(a[f],d)===!1)break}else for(;g<h;)if(c.apply(a[g++],d)===!1)break}else if(i){for(f in a)if(c.call(a[f],f,a[f])===!1)break}else for(;g<h;)if(c.call(a[g],g,a[g++])===!1)break;return a},trim:G?function(a){return a==null?"":G.call(a)}:function(a){return a==null?"":(a+"").replace(k,"").replace(l,"")},makeArray:function(a,b){var c=b||[];if(a!=null){var d=e.type(a);a.length==null||d==="string"||d==="function"||d==="regexp"||e.isWindow(a)?E.call(c,a):e.merge(c,a)}return c},inArray:function(a,b,c){var d;if(b){if(H)return H.call(b,a,c);d=b.length,c=c?c<0?Math.max(0,d+c):c:0;for(;c<d;c++)if(c in b&&b[c]===a)return c}return-1},merge:function(a,c){var d=a.length,e=0;if(typeof c.length=="number")for(var f=c.length;e<f;e++)a[d++]=c[e];else while(c[e]!==b)a[d++]=c[e++];a.length=d;return a},grep:function(a,b,c){var d=[],e;c=!!c;for(var f=0,g=a.length;f<g;f++)e=!!b(a[f],f),c!==e&&d.push(a[f]);return d},map:function(a,c,d){var f,g,h=[],i=0,j=a.length,k=a instanceof e||j!==b&&typeof j=="number"&&(j>0&&a[0]&&a[j-1]||j===0||e.isArray(a));if(k)for(;i<j;i++)f=c(a[i],i,d),f!=null&&(h[h.length]=f);else for(g in a)f=c(a[g],g,d),f!=null&&(h[h.length]=f);return h.concat.apply([],h)},guid:1,proxy:function(a,c){if(typeof c=="string"){var d=a[c];c=a,a=d}if(!e.isFunction(a))return b;var f=F.call(arguments,2),g=function(){return a.apply(c,f.concat(F.call(arguments)))};g.guid=a.guid=a.guid||g.guid||e.guid++;return g},access:function(a,c,d,f,g,h){var i=a.length;if(typeof c=="object"){for(var j in c)e.access(a,j,c[j],f,g,d);return a}if(d!==b){f=!h&&f&&e.isFunction(d);for(var k=0;k<i;k++)g(a[k],c,f?d.call(a[k],k,g(a[k],c)):d,h);return a}return i?g(a[0],c):b},now:function(){return(new Date).getTime()},uaMatch:function(a){a=a.toLowerCase();var b=r.exec(a)||s.exec(a)||t.exec(a)||a.indexOf("compatible")<0&&u.exec(a)||[];return{browser:b[1]||"",version:b[2]||"0"}},sub:function(){function a(b,c){return new a.fn.init(b,c)}e.extend(!0,a,this),a.superclass=this,a.fn=a.prototype=this(),a.fn.constructor=a,a.sub=this.sub,a.fn.init=function(d,f){f&&f instanceof e&&!(f instanceof a)&&(f=a(f));return e.fn.init.call(this,d,f,b)},a.fn.init.prototype=a.fn;var b=a(c);return a},browser:{}}),e.each("Boolean Number String Function Array Date RegExp Object".split(" "),function(a,b){I["[object "+b+"]"]=b.toLowerCase()}),z=e.uaMatch(y),z.browser&&(e.browser[z.browser]=!0,e.browser.version=z.version),e.browser.webkit&&(e.browser.safari=!0),j.test(" ")&&(k=/^[\s\xA0]+/,l=/[\s\xA0]+$/),h=e(c),c.addEventListener?B=function(){c.removeEventListener("DOMContentLoaded",B,!1),e.ready()}:c.attachEvent&&(B=function(){c.readyState==="complete"&&(c.detachEvent("onreadystatechange",B),e.ready())});return e}(),g={};f.Callbacks=function(a){a=a?g[a]||h(a):{};var c=[],d=[],e,i,j,k,l,m=function(b){var d,e,g,h,i;for(d=0,e=b.length;d<e;d++)g=b[d],h=f.type(g),h==="array"?m(g):h==="function"&&(!a.unique||!o.has(g))&&c.push(g)},n=function(b,f){f=f||[],e=!a.memory||[b,f],i=!0,l=j||0,j=0,k=c.length;for(;c&&l<k;l++)if(c[l].apply(b,f)===!1&&a.stopOnFalse){e=!0;break}i=!1,c&&(a.once?e===!0?o.disable():c=[]:d&&d.length&&(e=d.shift(),o.fireWith(e[0],e[1])))},o={add:function(){if(c){var a=c.length;m(arguments),i?k=c.length:e&&e!==!0&&(j=a,n(e[0],e[1]))}return this},remove:function(){if(c){var b=arguments,d=0,e=b.length;for(;d<e;d++)for(var f=0;f<c.length;f++)if(b[d]===c[f]){i&&f<=k&&(k--,f<=l&&l--),c.splice(f--,1);if(a.unique)break}}return this},has:function(a){if(c){var b=0,d=c.length;for(;b<d;b++)if(a===c[b])return!0}return!1},empty:function(){c=[];return this},disable:function(){c=d=e=b;return this},disabled:function(){return!c},lock:function(){d=b,(!e||e===!0)&&o.disable();return this},locked:function(){return!d},fireWith:function(b,c){d&&(i?a.once||d.push([b,c]):(!a.once||!e)&&n(b,c));return this},fire:function(){o.fireWith(this,arguments);return this},fired:function(){return!!e}};return o};var i=[].slice;f.extend({Deferred:function(a){var b=f.Callbacks("once memory"),c=f.Callbacks("once memory"),d=f.Callbacks("memory"),e="pending",g={resolve:b,reject:c,notify:d},h={done:b.add,fail:c.add,progress:d.add,state:function(){return e},isResolved:b.fired,isRejected:c.fired,then:function(a,b,c){i.done(a).fail(b).progress(c);return this},always:function(){i.done.apply(i,arguments).fail.apply(i,arguments);return this},pipe:function(a,b,c){return f.Deferred(function(d){f.each({done:[a,"resolve"],fail:[b,"reject"],progress:[c,"notify"]},function(a,b){var c=b[0],e=b[1],g;f.isFunction(c)?i[a](function(){g=c.apply(this,arguments),g&&f.isFunction(g.promise)?g.promise().then(d.resolve,d.reject,d.notify):d[e+"With"](this===i?d:this,[g])}):i[a](d[e])})}).promise()},promise:function(a){if(a==null)a=h;else for(var b in h)a[b]=h[b];return a}},i=h.promise({}),j;for(j in g)i[j]=g[j].fire,i[j+"With"]=g[j].fireWith;i.done(function(){e="resolved"},c.disable,d.lock).fail(function(){e="rejected"},b.disable,d.lock),a&&a.call(i,i);return i},when:function(a){function m(a){return function(b){e[a]=arguments.length>1?i.call(arguments,0):b,j.notifyWith(k,e)}}function l(a){return function(c){b[a]=arguments.length>1?i.call(arguments,0):c,--g||j.resolveWith(j,b)}}var b=i.call(arguments,0),c=0,d=b.length,e=Array(d),g=d,h=d,j=d<=1&&a&&f.isFunction(a.promise)?a:f.Deferred(),k=j.promise();if(d>1){for(;c<d;c++)b[c]&&b[c].promise&&f.isFunction(b[c].promise)?b[c].promise().then(l(c),j.reject,m(c)):--g;g||j.resolveWith(j,b)}else j!==a&&j.resolveWith(j,d?[a]:[]);return k}}),f.support=function(){var b,d,e,g,h,i,j,k,l,m,n,o,p,q=c.createElement("div"),r=c.documentElement;q.setAttribute("className","t"),q.innerHTML="   <link/><table></table><a href='/a' style='top:1px;float:left;opacity:.55;'>a</a><input type='checkbox'/>",d=q.getElementsByTagName("*"),e=q.getElementsByTagName("a")[0];if(!d||!d.length||!e)return{};g=c.createElement("select"),h=g.appendChild(c.createElement("option")),i=q.getElementsByTagName("input")[0],b={leadingWhitespace:q.firstChild.nodeType===3,tbody:!q.getElementsByTagName("tbody").length,htmlSerialize:!!q.getElementsByTagName("link").length,style:/top/.test(e.getAttribute("style")),hrefNormalized:e.getAttribute("href")==="/a",opacity:/^0.55/.test(e.style.opacity),cssFloat:!!e.style.cssFloat,checkOn:i.value==="on",optSelected:h.selected,getSetAttribute:q.className!=="t",enctype:!!c.createElement("form").enctype,html5Clone:c.createElement("nav").cloneNode(!0).outerHTML!=="<:nav></:nav>",submitBubbles:!0,changeBubbles:!0,focusinBubbles:!1,deleteExpando:!0,noCloneEvent:!0,inlineBlockNeedsLayout:!1,shrinkWrapBlocks:!1,reliableMarginRight:!0},i.checked=!0,b.noCloneChecked=i.cloneNode(!0).checked,g.disabled=!0,b.optDisabled=!h.disabled;try{delete q.test}catch(s){b.deleteExpando=!1}!q.addEventListener&&q.attachEvent&&q.fireEvent&&(q.attachEvent("onclick",function(){b.noCloneEvent=!1}),q.cloneNode(!0).fireEvent("onclick")),i=c.createElement("input"),i.value="t",i.setAttribute("type","radio"),b.radioValue=i.value==="t",i.setAttribute("checked","checked"),q.appendChild(i),k=c.createDocumentFragment(),k.appendChild(q.lastChild),b.checkClone=k.cloneNode(!0).cloneNode(!0).lastChild.checked,b.appendChecked=i.checked,k.removeChild(i),k.appendChild(q),q.innerHTML="",a.getComputedStyle&&(j=c.createElement("div"),j.style.width="0",j.style.marginRight="0",q.style.width="2px",q.appendChild(j),b.reliableMarginRight=(parseInt((a.getComputedStyle(j,null)||{marginRight:0}).marginRight,10)||0)===0);if(q.attachEvent)for(o in{submit:1,change:1,focusin:1})n="on"+o,p=n in q,p||(q.setAttribute(n,"return;"),p=typeof q[n]=="function"),b[o+"Bubbles"]=p;k.removeChild(q),k=g=h=j=q=i=null,f(function(){var a,d,e,g,h,i,j,k,m,n,o,r=c.getElementsByTagName("body")[0];!r||(j=1,k="position:absolute;top:0;left:0;width:1px;height:1px;margin:0;",m="visibility:hidden;border:0;",n="style='"+k+"border:5px solid #000;padding:0;'",o="<div "+n+"><div></div></div>"+"<table "+n+" cellpadding='0' cellspacing='0'>"+"<tr><td></td></tr></table>",a=c.createElement("div"),a.style.cssText=m+"width:0;height:0;position:static;top:0;margin-top:"+j+"px",r.insertBefore(a,r.firstChild),q=c.createElement("div"),a.appendChild(q),q.innerHTML="<table><tr><td style='padding:0;border:0;display:none'></td><td>t</td></tr></table>",l=q.getElementsByTagName("td"),p=l[0].offsetHeight===0,l[0].style.display="",l[1].style.display="none",b.reliableHiddenOffsets=p&&l[0].offsetHeight===0,q.innerHTML="",q.style.width=q.style.paddingLeft="1px",f.boxModel=b.boxModel=q.offsetWidth===2,typeof q.style.zoom!="undefined"&&(q.style.display="inline",q.style.zoom=1,b.inlineBlockNeedsLayout=q.offsetWidth===2,q.style.display="",q.innerHTML="<div style='width:4px;'></div>",b.shrinkWrapBlocks=q.offsetWidth!==2),q.style.cssText=k+m,q.innerHTML=o,d=q.firstChild,e=d.firstChild,h=d.nextSibling.firstChild.firstChild,i={doesNotAddBorder:e.offsetTop!==5,doesAddBorderForTableAndCells:h.offsetTop===5},e.style.position="fixed",e.style.top="20px",i.fixedPosition=e.offsetTop===20||e.offsetTop===15,e.style.position=e.style.top="",d.style.overflow="hidden",d.style.position="relative",i.subtractsBorderForOverflowNotVisible=e.offsetTop===-5,i.doesNotIncludeMarginInBodyOffset=r.offsetTop!==j,r.removeChild(a),q=a=null,f.extend(b,i))});return b}();var j=/^(?:\{.*\}|\[.*\])$/,k=/([A-Z])/g;f.extend({cache:{},uuid:0,expando:"jQuery"+(f.fn.jquery+Math.random()).replace(/\D/g,""),noData:{embed:!0,object:"clsid:D27CDB6E-AE6D-11cf-96B8-444553540000",applet:!0},hasData:function(a){a=a.nodeType?f.cache[a[f.expando]]:a[f.expando];return!!a&&!m(a)},data:function(a,c,d,e){if(!!f.acceptData(a)){var g,h,i,j=f.expando,k=typeof c=="string",l=a.nodeType,m=l?f.cache:a,n=l?a[j]:a[j]&&j,o=c==="events";if((!n||!m[n]||!o&&!e&&!m[n].data)&&k&&d===b)return;n||(l?a[j]=n=++f.uuid:n=j),m[n]||(m[n]={},l||(m[n].toJSON=f.noop));if(typeof c=="object"||typeof c=="function")e?m[n]=f.extend(m[n],c):m[n].data=f.extend(m[n].data,c);g=h=m[n],e||(h.data||(h.data={}),h=h.data),d!==b&&(h[f.camelCase(c)]=d);if(o&&!h[c])return g.events;k?(i=h[c],i==null&&(i=h[f.camelCase(c)])):i=h;return i}},removeData:function(a,b,c){if(!!f.acceptData(a)){var d,e,g,h=f.expando,i=a.nodeType,j=i?f.cache:a,k=i?a[h]:h;if(!j[k])return;if(b){d=c?j[k]:j[k].data;if(d){f.isArray(b)||(b in d?b=[b]:(b=f.camelCase(b),b in d?b=[b]:b=b.split(" ")));for(e=0,g=b.length;e<g;e++)delete d[b[e]];if(!(c?m:f.isEmptyObject)(d))return}}if(!c){delete j[k].data;if(!m(j[k]))return}f.support.deleteExpando||!j.setInterval?delete j[k]:j[k]=null,i&&(f.support.deleteExpando?delete a[h]:a.removeAttribute?a.removeAttribute(h):a[h]=null)}},_data:function(a,b,c){return f.data(a,b,c,!0)},acceptData:function(a){if(a.nodeName){var b=f.noData[a.nodeName.toLowerCase()];if(b)return b!==!0&&a.getAttribute("classid")===b}return!0}}),f.fn.extend({data:function(a,c){var d,e,g,h=null;if(typeof a=="undefined"){if(this.length){h=f.data(this[0]);if(this[0].nodeType===1&&!f._data(this[0],"parsedAttrs")){e=this[0].attributes;for(var i=0,j=e.length;i<j;i++)g=e[i].name,g.indexOf("data-")===0&&(g=f.camelCase(g.substring(5)),l(this[0],g,h[g]));f._data(this[0],"parsedAttrs",!0)}}return h}if(typeof a=="object")return this.each(function(){f.data(this,a)});d=a.split("."),d[1]=d[1]?"."+d[1]:"";if(c===b){h=this.triggerHandler("getData"+d[1]+"!",[d[0]]),h===b&&this.length&&(h=f.data(this[0],a),h=l(this[0],a,h));return h===b&&d[1]?this.data(d[0]):h}return this.each(function(){var b=f(this),e=[d[0],c];b.triggerHandler("setData"+d[1]+"!",e),f.data(this,a,c),b.triggerHandler("changeData"+d[1]+"!",e)})},removeData:function(a){return this.each(function(){f.removeData(this,a)})}}),f.extend({_mark:function(a,b){a&&(b=(b||"fx")+"mark",f._data(a,b,(f._data(a,b)||0)+1))},_unmark:function(a,b,c){a!==!0&&(c=b,b=a,a=!1);if(b){c=c||"fx";var d=c+"mark",e=a?0:(f._data(b,d)||1)-1;e?f._data(b,d,e):(f.removeData(b,d,!0),n(b,c,"mark"))}},queue:function(a,b,c){var d;if(a){b=(b||"fx")+"queue",d=f._data(a,b),c&&(!d||f.isArray(c)?d=f._data(a,b,f.makeArray(c)):d.push(c));return d||[]}},dequeue:function(a,b){b=b||"fx";var c=f.queue(a,b),d=c.shift(),e={};d==="inprogress"&&(d=c.shift()),d&&(b==="fx"&&c.unshift("inprogress"),f._data(a,b+".run",e),d.call(a,function(){f.dequeue(a,b)},e)),c.length||(f.removeData(a,b+"queue "+b+".run",!0),n(a,b,"queue"))}}),f.fn.extend({queue:function(a,c){typeof a!="string"&&(c=a,a="fx");if(c===b)return f.queue(this[0],a);return this.each(function(){var b=f.queue(this,a,c);a==="fx"&&b[0]!=="inprogress"&&f.dequeue(this,a)})},dequeue:function(a){return this.each(function(){f.dequeue(this,a)})},delay:function(a,b){a=f.fx?f.fx.speeds[a]||a:a,b=b||"fx";return this.queue(b,function(b,c){var d=setTimeout(b,a);c.stop=function(){clearTimeout(d)}})},clearQueue:function(a){return this.queue(a||"fx",[])},promise:function(a,c){function m(){--h||d.resolveWith(e,[e])}typeof a!="string"&&(c=a,a=b),a=a||"fx";var d=f.Deferred(),e=this,g=e.length,h=1,i=a+"defer",j=a+"queue",k=a+"mark",l;while(g--)if(l=f.data(e[g],i,b,!0)||(f.data(e[g],j,b,!0)||f.data(e[g],k,b,!0))&&f.data(e[g],i,f.Callbacks("once memory"),!0))h++,l.add(m);m();return d.promise()}});var o=/[\n\t\r]/g,p=/\s+/,q=/\r/g,r=/^(?:button|input)$/i,s=/^(?:button|input|object|select|textarea)$/i,t=/^a(?:rea)?$/i,u=/^(?:autofocus|autoplay|async|checked|controls|defer|disabled|hidden|loop|multiple|open|readonly|required|scoped|selected)$/i,v=f.support.getSetAttribute,w,x,y;f.fn.extend({attr:function(a,b){return f.access(this,a,b,!0,f.attr)},removeAttr:function(a){return this.each(function(){f.removeAttr(this,a)})},prop:function(a,b){return f.access(this,a,b,!0,f.prop)},removeProp:function(a){a=f.propFix[a]||a;return this.each(function(){try{this[a]=b,delete this[a]}catch(c){}})},addClass:function(a){var b,c,d,e,g,h,i;if(f.isFunction(a))return this.each(function(b){f(this).addClass(a.call(this,b,this.className))});if(a&&typeof a=="string"){b=a.split(p);for(c=0,d=this.length;c<d;c++){e=this[c];if(e.nodeType===1)if(!e.className&&b.length===1)e.className=a;else{g=" "+e.className+" ";for(h=0,i=b.length;h<i;h++)~g.indexOf(" "+b[h]+" ")||(g+=b[h]+" ");e.className=f.trim(g)}}}return this},removeClass:function(a){var c,d,e,g,h,i,j;if(f.isFunction(a))return this.each(function(b){f(this).removeClass(a.call(this,b,this.className))});if(a&&typeof a=="string"||a===b){c=(a||"").split(p);for(d=0,e=this.length;d<e;d++){g=this[d];if(g.nodeType===1&&g.className)if(a){h=(" "+g.className+" ").replace(o," ");for(i=0,j=c.length;i<j;i++)h=h.replace(" "+c[i]+" "," ");g.className=f.trim(h)}else g.className=""}}return this},toggleClass:function(a,b){var c=typeof a,d=typeof b=="boolean";if(f.isFunction(a))return this.each(function(c){f(this).toggleClass(a.call(this,c,this.className,b),b)});return this.each(function(){if(c==="string"){var e,g=0,h=f(this),i=b,j=a.split(p);while(e=j[g++])i=d?i:!h.hasClass(e),h[i?"addClass":"removeClass"](e)}else if(c==="undefined"||c==="boolean")this.className&&f._data(this,"__className__",this.className),this.className=this.className||a===!1?"":f._data(this,"__className__")||""})},hasClass:function(a){var b=" "+a+" ",c=0,d=this.length;for(;c<d;c++)if(this[c].nodeType===1&&(" "+this[c].className+" ").replace(o," ").indexOf(b)>-1)return!0;return!1},val:function(a){var c,d,e,g=this[0];{if(!!arguments.length){e=f.isFunction(a);return this.each(function(d){var g=f(this),h;if(this.nodeType===1){e?h=a.call(this,d,g.val()):h=a,h==null?h="":typeof h=="number"?h+="":f.isArray(h)&&(h=f.map(h,function(a){return a==null?"":a+""})),c=f.valHooks[this.nodeName.toLowerCase()]||f.valHooks[this.type];if(!c||!("set"in c)||c.set(this,h,"value")===b)this.value=h}})}if(g){c=f.valHooks[g.nodeName.toLowerCase()]||f.valHooks[g.type];if(c&&"get"in c&&(d=c.get(g,"value"))!==b)return d;d=g.value;return typeof d=="string"?d.replace(q,""):d==null?"":d}}}}),f.extend({valHooks:{option:{get:function(a){var b=a.attributes.value;return!b||b.specified?a.value:a.text}},select:{get:function(a){var b,c,d,e,g=a.selectedIndex,h=[],i=a.options,j=a.type==="select-one";if(g<0)return null;c=j?g:0,d=j?g+1:i.length;for(;c<d;c++){e=i[c];if(e.selected&&(f.support.optDisabled?!e.disabled:e.getAttribute("disabled")===null)&&(!e.parentNode.disabled||!f.nodeName(e.parentNode,"optgroup"))){b=f(e).val();if(j)return b;h.push(b)}}if(j&&!h.length&&i.length)return f(i[g]).val();return h},set:function(a,b){var c=f.makeArray(b);f(a).find("option").each(function(){this.selected=f.inArray(f(this).val(),c)>=0}),c.length||(a.selectedIndex=-1);return c}}},attrFn:{val:!0,css:!0,html:!0,text:!0,data:!0,width:!0,height:!0,offset:!0},attr:function(a,c,d,e){var g,h,i,j=a.nodeType;if(!!a&&j!==3&&j!==8&&j!==2){if(e&&c in f.attrFn)return f(a)[c](d);if(typeof a.getAttribute=="undefined")return f.prop(a,c,d);i=j!==1||!f.isXMLDoc(a),i&&(c=c.toLowerCase(),h=f.attrHooks[c]||(u.test(c)?x:w));if(d!==b){if(d===null){f.removeAttr(a,c);return}if(h&&"set"in h&&i&&(g=h.set(a,d,c))!==b)return g;a.setAttribute(c,""+d);return d}if(h&&"get"in h&&i&&(g=h.get(a,c))!==null)return g;g=a.getAttribute(c);return g===null?b:g}},removeAttr:function(a,b){var c,d,e,g,h=0;if(b&&a.nodeType===1){d=b.toLowerCase().split(p),g=d.length;for(;h<g;h++)e=d[h],e&&(c=f.propFix[e]||e,f.attr(a,e,""),a.removeAttribute(v?e:c),u.test(e)&&c in a&&(a[c]=!1))}},attrHooks:{type:{set:function(a,b){if(r.test(a.nodeName)&&a.parentNode)f.error("type property can't be changed");else if(!f.support.radioValue&&b==="radio"&&f.nodeName(a,"input")){var c=a.value;a.setAttribute("type",b),c&&(a.value=c);return b}}},value:{get:function(a,b){if(w&&f.nodeName(a,"button"))return w.get(a,b);return b in a?a.value:null},set:function(a,b,c){if(w&&f.nodeName(a,"button"))return w.set(a,b,c);a.value=b}}},propFix:{tabindex:"tabIndex",readonly:"readOnly","for":"htmlFor","class":"className",maxlength:"maxLength",cellspacing:"cellSpacing",cellpadding:"cellPadding",rowspan:"rowSpan",colspan:"colSpan",usemap:"useMap",frameborder:"frameBorder",contenteditable:"contentEditable"},prop:function(a,c,d){var e,g,h,i=a.nodeType;if(!!a&&i!==3&&i!==8&&i!==2){h=i!==1||!f.isXMLDoc(a),h&&(c=f.propFix[c]||c,g=f.propHooks[c]);return d!==b?g&&"set"in g&&(e=g.set(a,d,c))!==b?e:a[c]=d:g&&"get"in g&&(e=g.get(a,c))!==null?e:a[c]}},propHooks:{tabIndex:{get:function(a){var c=a.getAttributeNode("tabindex");return c&&c.specified?parseInt(c.value,10):s.test(a.nodeName)||t.test(a.nodeName)&&a.href?0:b}}}}),f.attrHooks.tabindex=f.propHooks.tabIndex,x={get:function(a,c){var d,e=f.prop(a,c);return e===!0||typeof e!="boolean"&&(d=a.getAttributeNode(c))&&d.nodeValue!==!1?c.toLowerCase():b},set:function(a,b,c){var d;b===!1?f.removeAttr(a,c):(d=f.propFix[c]||c,d in a&&(a[d]=!0),a.setAttribute(c,c.toLowerCase()));return c}},v||(y={name:!0,id:!0},w=f.valHooks.button={get:function(a,c){var d;d=a.getAttributeNode(c);return d&&(y[c]?d.nodeValue!=="":d.specified)?d.nodeValue:b},set:function(a,b,d){var e=a.getAttributeNode(d);e||(e=c.createAttribute(d),a.setAttributeNode(e));return e.nodeValue=b+""}},f.attrHooks.tabindex.set=w.set,f.each(["width","height"],function(a,b){f.attrHooks[b]=f.extend(f.attrHooks[b],{set:function(a,c){if(c===""){a.setAttribute(b,"auto");return c}}})}),f.attrHooks.contenteditable={get:w.get,set:function(a,b,c){b===""&&(b="false"),w.set(a,b,c)}}),f.support.hrefNormalized||f.each(["href","src","width","height"],function(a,c){f.attrHooks[c]=f.extend(f.attrHooks[c],{get:function(a){var d=a.getAttribute(c,2);return d===null?b:d}})}),f.support.style||(f.attrHooks.style={get:function(a){return a.style.cssText.toLowerCase()||b},set:function(a,b){return a.style.cssText=""+b}}),f.support.optSelected||(f.propHooks.selected=f.extend(f.propHooks.selected,{get:function(a){var b=a.parentNode;b&&(b.selectedIndex,b.parentNode&&b.parentNode.selectedIndex);return null}})),f.support.enctype||(f.propFix.enctype="encoding"),f.support.checkOn||f.each(["radio","checkbox"],function(){f.valHooks[this]={get:function(a){return a.getAttribute("value")===null?"on":a.value}}}),f.each(["radio","checkbox"],function(){f.valHooks[this]=f.extend(f.valHooks[this],{set:function(a,b){if(f.isArray(b))return a.checked=f.inArray(f(a).val(),b)>=0}})});var z=/^(?:textarea|input|select)$/i,A=/^([^\.]*)?(?:\.(.+))?$/,B=/\bhover(\.\S+)?\b/,C=/^key/,D=/^(?:mouse|contextmenu)|click/,E=/^(?:focusinfocus|focusoutblur)$/,F=/^(\w*)(?:#([\w\-]+))?(?:\.([\w\-]+))?$/,G=function(a){var b=F.exec(a);b&&(b[1]=(b[1]||"").toLowerCase(),b[3]=b[3]&&new RegExp("(?:^|\\s)"+b[3]+"(?:\\s|$)"));return b},H=function(a,b){var c=a.attributes||{};return(!b[1]||a.nodeName.toLowerCase()===b[1])&&(!b[2]||(c.id||{}).value===b[2])&&(!b[3]||b[3].test((c["class"]||{}).value))},I=function(a){return f.event.special.hover?a:a.replace(B,"mouseenter$1 mouseleave$1")};
f.event={add:function(a,c,d,e,g){var h,i,j,k,l,m,n,o,p,q,r,s;if(!(a.nodeType===3||a.nodeType===8||!c||!d||!(h=f._data(a)))){d.handler&&(p=d,d=p.handler),d.guid||(d.guid=f.guid++),j=h.events,j||(h.events=j={}),i=h.handle,i||(h.handle=i=function(a){return typeof f!="undefined"&&(!a||f.event.triggered!==a.type)?f.event.dispatch.apply(i.elem,arguments):b},i.elem=a),c=f.trim(I(c)).split(" ");for(k=0;k<c.length;k++){l=A.exec(c[k])||[],m=l[1],n=(l[2]||"").split(".").sort(),s=f.event.special[m]||{},m=(g?s.delegateType:s.bindType)||m,s=f.event.special[m]||{},o=f.extend({type:m,origType:l[1],data:e,handler:d,guid:d.guid,selector:g,quick:G(g),namespace:n.join(".")},p),r=j[m];if(!r){r=j[m]=[],r.delegateCount=0;if(!s.setup||s.setup.call(a,e,n,i)===!1)a.addEventListener?a.addEventListener(m,i,!1):a.attachEvent&&a.attachEvent("on"+m,i)}s.add&&(s.add.call(a,o),o.handler.guid||(o.handler.guid=d.guid)),g?r.splice(r.delegateCount++,0,o):r.push(o),f.event.global[m]=!0}a=null}},global:{},remove:function(a,b,c,d,e){var g=f.hasData(a)&&f._data(a),h,i,j,k,l,m,n,o,p,q,r,s;if(!!g&&!!(o=g.events)){b=f.trim(I(b||"")).split(" ");for(h=0;h<b.length;h++){i=A.exec(b[h])||[],j=k=i[1],l=i[2];if(!j){for(j in o)f.event.remove(a,j+b[h],c,d,!0);continue}p=f.event.special[j]||{},j=(d?p.delegateType:p.bindType)||j,r=o[j]||[],m=r.length,l=l?new RegExp("(^|\\.)"+l.split(".").sort().join("\\.(?:.*\\.)?")+"(\\.|$)"):null;for(n=0;n<r.length;n++)s=r[n],(e||k===s.origType)&&(!c||c.guid===s.guid)&&(!l||l.test(s.namespace))&&(!d||d===s.selector||d==="**"&&s.selector)&&(r.splice(n--,1),s.selector&&r.delegateCount--,p.remove&&p.remove.call(a,s));r.length===0&&m!==r.length&&((!p.teardown||p.teardown.call(a,l)===!1)&&f.removeEvent(a,j,g.handle),delete o[j])}f.isEmptyObject(o)&&(q=g.handle,q&&(q.elem=null),f.removeData(a,["events","handle"],!0))}},customEvent:{getData:!0,setData:!0,changeData:!0},trigger:function(c,d,e,g){if(!e||e.nodeType!==3&&e.nodeType!==8){var h=c.type||c,i=[],j,k,l,m,n,o,p,q,r,s;if(E.test(h+f.event.triggered))return;h.indexOf("!")>=0&&(h=h.slice(0,-1),k=!0),h.indexOf(".")>=0&&(i=h.split("."),h=i.shift(),i.sort());if((!e||f.event.customEvent[h])&&!f.event.global[h])return;c=typeof c=="object"?c[f.expando]?c:new f.Event(h,c):new f.Event(h),c.type=h,c.isTrigger=!0,c.exclusive=k,c.namespace=i.join("."),c.namespace_re=c.namespace?new RegExp("(^|\\.)"+i.join("\\.(?:.*\\.)?")+"(\\.|$)"):null,o=h.indexOf(":")<0?"on"+h:"";if(!e){j=f.cache;for(l in j)j[l].events&&j[l].events[h]&&f.event.trigger(c,d,j[l].handle.elem,!0);return}c.result=b,c.target||(c.target=e),d=d!=null?f.makeArray(d):[],d.unshift(c),p=f.event.special[h]||{};if(p.trigger&&p.trigger.apply(e,d)===!1)return;r=[[e,p.bindType||h]];if(!g&&!p.noBubble&&!f.isWindow(e)){s=p.delegateType||h,m=E.test(s+h)?e:e.parentNode,n=null;for(;m;m=m.parentNode)r.push([m,s]),n=m;n&&n===e.ownerDocument&&r.push([n.defaultView||n.parentWindow||a,s])}for(l=0;l<r.length&&!c.isPropagationStopped();l++)m=r[l][0],c.type=r[l][1],q=(f._data(m,"events")||{})[c.type]&&f._data(m,"handle"),q&&q.apply(m,d),q=o&&m[o],q&&f.acceptData(m)&&q.apply(m,d)===!1&&c.preventDefault();c.type=h,!g&&!c.isDefaultPrevented()&&(!p._default||p._default.apply(e.ownerDocument,d)===!1)&&(h!=="click"||!f.nodeName(e,"a"))&&f.acceptData(e)&&o&&e[h]&&(h!=="focus"&&h!=="blur"||c.target.offsetWidth!==0)&&!f.isWindow(e)&&(n=e[o],n&&(e[o]=null),f.event.triggered=h,e[h](),f.event.triggered=b,n&&(e[o]=n));return c.result}},dispatch:function(c){c=f.event.fix(c||a.event);var d=(f._data(this,"events")||{})[c.type]||[],e=d.delegateCount,g=[].slice.call(arguments,0),h=!c.exclusive&&!c.namespace,i=[],j,k,l,m,n,o,p,q,r,s,t;g[0]=c,c.delegateTarget=this;if(e&&!c.target.disabled&&(!c.button||c.type!=="click")){m=f(this),m.context=this.ownerDocument||this;for(l=c.target;l!=this;l=l.parentNode||this){o={},q=[],m[0]=l;for(j=0;j<e;j++)r=d[j],s=r.selector,o[s]===b&&(o[s]=r.quick?H(l,r.quick):m.is(s)),o[s]&&q.push(r);q.length&&i.push({elem:l,matches:q})}}d.length>e&&i.push({elem:this,matches:d.slice(e)});for(j=0;j<i.length&&!c.isPropagationStopped();j++){p=i[j],c.currentTarget=p.elem;for(k=0;k<p.matches.length&&!c.isImmediatePropagationStopped();k++){r=p.matches[k];if(h||!c.namespace&&!r.namespace||c.namespace_re&&c.namespace_re.test(r.namespace))c.data=r.data,c.handleObj=r,n=((f.event.special[r.origType]||{}).handle||r.handler).apply(p.elem,g),n!==b&&(c.result=n,n===!1&&(c.preventDefault(),c.stopPropagation()))}}return c.result},props:"attrChange attrName relatedNode srcElement altKey bubbles cancelable ctrlKey currentTarget eventPhase metaKey relatedTarget shiftKey target timeStamp view which".split(" "),fixHooks:{},keyHooks:{props:"char charCode key keyCode".split(" "),filter:function(a,b){a.which==null&&(a.which=b.charCode!=null?b.charCode:b.keyCode);return a}},mouseHooks:{props:"button buttons clientX clientY fromElement offsetX offsetY pageX pageY screenX screenY toElement".split(" "),filter:function(a,d){var e,f,g,h=d.button,i=d.fromElement;a.pageX==null&&d.clientX!=null&&(e=a.target.ownerDocument||c,f=e.documentElement,g=e.body,a.pageX=d.clientX+(f&&f.scrollLeft||g&&g.scrollLeft||0)-(f&&f.clientLeft||g&&g.clientLeft||0),a.pageY=d.clientY+(f&&f.scrollTop||g&&g.scrollTop||0)-(f&&f.clientTop||g&&g.clientTop||0)),!a.relatedTarget&&i&&(a.relatedTarget=i===a.target?d.toElement:i),!a.which&&h!==b&&(a.which=h&1?1:h&2?3:h&4?2:0);return a}},fix:function(a){if(a[f.expando])return a;var d,e,g=a,h=f.event.fixHooks[a.type]||{},i=h.props?this.props.concat(h.props):this.props;a=f.Event(g);for(d=i.length;d;)e=i[--d],a[e]=g[e];a.target||(a.target=g.srcElement||c),a.target.nodeType===3&&(a.target=a.target.parentNode),a.metaKey===b&&(a.metaKey=a.ctrlKey);return h.filter?h.filter(a,g):a},special:{ready:{setup:f.bindReady},load:{noBubble:!0},focus:{delegateType:"focusin"},blur:{delegateType:"focusout"},beforeunload:{setup:function(a,b,c){f.isWindow(this)&&(this.onbeforeunload=c)},teardown:function(a,b){this.onbeforeunload===b&&(this.onbeforeunload=null)}}},simulate:function(a,b,c,d){var e=f.extend(new f.Event,c,{type:a,isSimulated:!0,originalEvent:{}});d?f.event.trigger(e,null,b):f.event.dispatch.call(b,e),e.isDefaultPrevented()&&c.preventDefault()}},f.event.handle=f.event.dispatch,f.removeEvent=c.removeEventListener?function(a,b,c){a.removeEventListener&&a.removeEventListener(b,c,!1)}:function(a,b,c){a.detachEvent&&a.detachEvent("on"+b,c)},f.Event=function(a,b){if(!(this instanceof f.Event))return new f.Event(a,b);a&&a.type?(this.originalEvent=a,this.type=a.type,this.isDefaultPrevented=a.defaultPrevented||a.returnValue===!1||a.getPreventDefault&&a.getPreventDefault()?K:J):this.type=a,b&&f.extend(this,b),this.timeStamp=a&&a.timeStamp||f.now(),this[f.expando]=!0},f.Event.prototype={preventDefault:function(){this.isDefaultPrevented=K;var a=this.originalEvent;!a||(a.preventDefault?a.preventDefault():a.returnValue=!1)},stopPropagation:function(){this.isPropagationStopped=K;var a=this.originalEvent;!a||(a.stopPropagation&&a.stopPropagation(),a.cancelBubble=!0)},stopImmediatePropagation:function(){this.isImmediatePropagationStopped=K,this.stopPropagation()},isDefaultPrevented:J,isPropagationStopped:J,isImmediatePropagationStopped:J},f.each({mouseenter:"mouseover",mouseleave:"mouseout"},function(a,b){f.event.special[a]={delegateType:b,bindType:b,handle:function(a){var c=this,d=a.relatedTarget,e=a.handleObj,g=e.selector,h;if(!d||d!==c&&!f.contains(c,d))a.type=e.origType,h=e.handler.apply(this,arguments),a.type=b;return h}}}),f.support.submitBubbles||(f.event.special.submit={setup:function(){if(f.nodeName(this,"form"))return!1;f.event.add(this,"click._submit keypress._submit",function(a){var c=a.target,d=f.nodeName(c,"input")||f.nodeName(c,"button")?c.form:b;d&&!d._submit_attached&&(f.event.add(d,"submit._submit",function(a){this.parentNode&&!a.isTrigger&&f.event.simulate("submit",this.parentNode,a,!0)}),d._submit_attached=!0)})},teardown:function(){if(f.nodeName(this,"form"))return!1;f.event.remove(this,"._submit")}}),f.support.changeBubbles||(f.event.special.change={setup:function(){if(z.test(this.nodeName)){if(this.type==="checkbox"||this.type==="radio")f.event.add(this,"propertychange._change",function(a){a.originalEvent.propertyName==="checked"&&(this._just_changed=!0)}),f.event.add(this,"click._change",function(a){this._just_changed&&!a.isTrigger&&(this._just_changed=!1,f.event.simulate("change",this,a,!0))});return!1}f.event.add(this,"beforeactivate._change",function(a){var b=a.target;z.test(b.nodeName)&&!b._change_attached&&(f.event.add(b,"change._change",function(a){this.parentNode&&!a.isSimulated&&!a.isTrigger&&f.event.simulate("change",this.parentNode,a,!0)}),b._change_attached=!0)})},handle:function(a){var b=a.target;if(this!==b||a.isSimulated||a.isTrigger||b.type!=="radio"&&b.type!=="checkbox")return a.handleObj.handler.apply(this,arguments)},teardown:function(){f.event.remove(this,"._change");return z.test(this.nodeName)}}),f.support.focusinBubbles||f.each({focus:"focusin",blur:"focusout"},function(a,b){var d=0,e=function(a){f.event.simulate(b,a.target,f.event.fix(a),!0)};f.event.special[b]={setup:function(){d++===0&&c.addEventListener(a,e,!0)},teardown:function(){--d===0&&c.removeEventListener(a,e,!0)}}}),f.fn.extend({on:function(a,c,d,e,g){var h,i;if(typeof a=="object"){typeof c!="string"&&(d=c,c=b);for(i in a)this.on(i,c,d,a[i],g);return this}d==null&&e==null?(e=c,d=c=b):e==null&&(typeof c=="string"?(e=d,d=b):(e=d,d=c,c=b));if(e===!1)e=J;else if(!e)return this;g===1&&(h=e,e=function(a){f().off(a);return h.apply(this,arguments)},e.guid=h.guid||(h.guid=f.guid++));return this.each(function(){f.event.add(this,a,e,d,c)})},one:function(a,b,c,d){return this.on.call(this,a,b,c,d,1)},off:function(a,c,d){if(a&&a.preventDefault&&a.handleObj){var e=a.handleObj;f(a.delegateTarget).off(e.namespace?e.type+"."+e.namespace:e.type,e.selector,e.handler);return this}if(typeof a=="object"){for(var g in a)this.off(g,c,a[g]);return this}if(c===!1||typeof c=="function")d=c,c=b;d===!1&&(d=J);return this.each(function(){f.event.remove(this,a,d,c)})},bind:function(a,b,c){return this.on(a,null,b,c)},unbind:function(a,b){return this.off(a,null,b)},live:function(a,b,c){f(this.context).on(a,this.selector,b,c);return this},die:function(a,b){f(this.context).off(a,this.selector||"**",b);return this},delegate:function(a,b,c,d){return this.on(b,a,c,d)},undelegate:function(a,b,c){return arguments.length==1?this.off(a,"**"):this.off(b,a,c)},trigger:function(a,b){return this.each(function(){f.event.trigger(a,b,this)})},triggerHandler:function(a,b){if(this[0])return f.event.trigger(a,b,this[0],!0)},toggle:function(a){var b=arguments,c=a.guid||f.guid++,d=0,e=function(c){var e=(f._data(this,"lastToggle"+a.guid)||0)%d;f._data(this,"lastToggle"+a.guid,e+1),c.preventDefault();return b[e].apply(this,arguments)||!1};e.guid=c;while(d<b.length)b[d++].guid=c;return this.click(e)},hover:function(a,b){return this.mouseenter(a).mouseleave(b||a)}}),f.each("blur focus focusin focusout load resize scroll unload click dblclick mousedown mouseup mousemove mouseover mouseout mouseenter mouseleave change select submit keydown keypress keyup error contextmenu".split(" "),function(a,b){f.fn[b]=function(a,c){c==null&&(c=a,a=null);return arguments.length>0?this.on(b,null,a,c):this.trigger(b)},f.attrFn&&(f.attrFn[b]=!0),C.test(b)&&(f.event.fixHooks[b]=f.event.keyHooks),D.test(b)&&(f.event.fixHooks[b]=f.event.mouseHooks)}),function(){function x(a,b,c,e,f,g){for(var h=0,i=e.length;h<i;h++){var j=e[h];if(j){var k=!1;j=j[a];while(j){if(j[d]===c){k=e[j.sizset];break}if(j.nodeType===1){g||(j[d]=c,j.sizset=h);if(typeof b!="string"){if(j===b){k=!0;break}}else if(m.filter(b,[j]).length>0){k=j;break}}j=j[a]}e[h]=k}}}function w(a,b,c,e,f,g){for(var h=0,i=e.length;h<i;h++){var j=e[h];if(j){var k=!1;j=j[a];while(j){if(j[d]===c){k=e[j.sizset];break}j.nodeType===1&&!g&&(j[d]=c,j.sizset=h);if(j.nodeName.toLowerCase()===b){k=j;break}j=j[a]}e[h]=k}}}var a=/((?:\((?:\([^()]+\)|[^()]+)+\)|\[(?:\[[^\[\]]*\]|['"][^'"]*['"]|[^\[\]'"]+)+\]|\\.|[^ >+~,(\[\\]+)+|[>+~])(\s*,\s*)?((?:.|\r|\n)*)/g,d="sizcache"+(Math.random()+"").replace(".",""),e=0,g=Object.prototype.toString,h=!1,i=!0,j=/\\/g,k=/\r\n/g,l=/\W/;[0,0].sort(function(){i=!1;return 0});var m=function(b,d,e,f){e=e||[],d=d||c;var h=d;if(d.nodeType!==1&&d.nodeType!==9)return[];if(!b||typeof b!="string")return e;var i,j,k,l,n,q,r,t,u=!0,v=m.isXML(d),w=[],x=b;do{a.exec(""),i=a.exec(x);if(i){x=i[3],w.push(i[1]);if(i[2]){l=i[3];break}}}while(i);if(w.length>1&&p.exec(b))if(w.length===2&&o.relative[w[0]])j=y(w[0]+w[1],d,f);else{j=o.relative[w[0]]?[d]:m(w.shift(),d);while(w.length)b=w.shift(),o.relative[b]&&(b+=w.shift()),j=y(b,j,f)}else{!f&&w.length>1&&d.nodeType===9&&!v&&o.match.ID.test(w[0])&&!o.match.ID.test(w[w.length-1])&&(n=m.find(w.shift(),d,v),d=n.expr?m.filter(n.expr,n.set)[0]:n.set[0]);if(d){n=f?{expr:w.pop(),set:s(f)}:m.find(w.pop(),w.length===1&&(w[0]==="~"||w[0]==="+")&&d.parentNode?d.parentNode:d,v),j=n.expr?m.filter(n.expr,n.set):n.set,w.length>0?k=s(j):u=!1;while(w.length)q=w.pop(),r=q,o.relative[q]?r=w.pop():q="",r==null&&(r=d),o.relative[q](k,r,v)}else k=w=[]}k||(k=j),k||m.error(q||b);if(g.call(k)==="[object Array]")if(!u)e.push.apply(e,k);else if(d&&d.nodeType===1)for(t=0;k[t]!=null;t++)k[t]&&(k[t]===!0||k[t].nodeType===1&&m.contains(d,k[t]))&&e.push(j[t]);else for(t=0;k[t]!=null;t++)k[t]&&k[t].nodeType===1&&e.push(j[t]);else s(k,e);l&&(m(l,h,e,f),m.uniqueSort(e));return e};m.uniqueSort=function(a){if(u){h=i,a.sort(u);if(h)for(var b=1;b<a.length;b++)a[b]===a[b-1]&&a.splice(b--,1)}return a},m.matches=function(a,b){return m(a,null,null,b)},m.matchesSelector=function(a,b){return m(b,null,null,[a]).length>0},m.find=function(a,b,c){var d,e,f,g,h,i;if(!a)return[];for(e=0,f=o.order.length;e<f;e++){h=o.order[e];if(g=o.leftMatch[h].exec(a)){i=g[1],g.splice(1,1);if(i.substr(i.length-1)!=="\\"){g[1]=(g[1]||"").replace(j,""),d=o.find[h](g,b,c);if(d!=null){a=a.replace(o.match[h],"");break}}}}d||(d=typeof b.getElementsByTagName!="undefined"?b.getElementsByTagName("*"):[]);return{set:d,expr:a}},m.filter=function(a,c,d,e){var f,g,h,i,j,k,l,n,p,q=a,r=[],s=c,t=c&&c[0]&&m.isXML(c[0]);while(a&&c.length){for(h in o.filter)if((f=o.leftMatch[h].exec(a))!=null&&f[2]){k=o.filter[h],l=f[1],g=!1,f.splice(1,1);if(l.substr(l.length-1)==="\\")continue;s===r&&(r=[]);if(o.preFilter[h]){f=o.preFilter[h](f,s,d,r,e,t);if(!f)g=i=!0;else if(f===!0)continue}if(f)for(n=0;(j=s[n])!=null;n++)j&&(i=k(j,f,n,s),p=e^i,d&&i!=null?p?g=!0:s[n]=!1:p&&(r.push(j),g=!0));if(i!==b){d||(s=r),a=a.replace(o.match[h],"");if(!g)return[];break}}if(a===q)if(g==null)m.error(a);else break;q=a}return s},m.error=function(a){throw new Error("Syntax error, unrecognized expression: "+a)};var n=m.getText=function(a){var b,c,d=a.nodeType,e="";if(d){if(d===1||d===9){if(typeof a.textContent=="string")return a.textContent;if(typeof a.innerText=="string")return a.innerText.replace(k,"");for(a=a.firstChild;a;a=a.nextSibling)e+=n(a)}else if(d===3||d===4)return a.nodeValue}else for(b=0;c=a[b];b++)c.nodeType!==8&&(e+=n(c));return e},o=m.selectors={order:["ID","NAME","TAG"],match:{ID:/#((?:[\w\u00c0-\uFFFF\-]|\\.)+)/,CLASS:/\.((?:[\w\u00c0-\uFFFF\-]|\\.)+)/,NAME:/\[name=['"]*((?:[\w\u00c0-\uFFFF\-]|\\.)+)['"]*\]/,ATTR:/\[\s*((?:[\w\u00c0-\uFFFF\-]|\\.)+)\s*(?:(\S?=)\s*(?:(['"])(.*?)\3|(#?(?:[\w\u00c0-\uFFFF\-]|\\.)*)|)|)\s*\]/,TAG:/^((?:[\w\u00c0-\uFFFF\*\-]|\\.)+)/,CHILD:/:(only|nth|last|first)-child(?:\(\s*(even|odd|(?:[+\-]?\d+|(?:[+\-]?\d*)?n\s*(?:[+\-]\s*\d+)?))\s*\))?/,POS:/:(nth|eq|gt|lt|first|last|even|odd)(?:\((\d*)\))?(?=[^\-]|$)/,PSEUDO:/:((?:[\w\u00c0-\uFFFF\-]|\\.)+)(?:\((['"]?)((?:\([^\)]+\)|[^\(\)]*)+)\2\))?/},leftMatch:{},attrMap:{"class":"className","for":"htmlFor"},attrHandle:{href:function(a){return a.getAttribute("href")},type:function(a){return a.getAttribute("type")}},relative:{"+":function(a,b){var c=typeof b=="string",d=c&&!l.test(b),e=c&&!d;d&&(b=b.toLowerCase());for(var f=0,g=a.length,h;f<g;f++)if(h=a[f]){while((h=h.previousSibling)&&h.nodeType!==1);a[f]=e||h&&h.nodeName.toLowerCase()===b?h||!1:h===b}e&&m.filter(b,a,!0)},">":function(a,b){var c,d=typeof b=="string",e=0,f=a.length;if(d&&!l.test(b)){b=b.toLowerCase();for(;e<f;e++){c=a[e];if(c){var g=c.parentNode;a[e]=g.nodeName.toLowerCase()===b?g:!1}}}else{for(;e<f;e++)c=a[e],c&&(a[e]=d?c.parentNode:c.parentNode===b);d&&m.filter(b,a,!0)}},"":function(a,b,c){var d,f=e++,g=x;typeof b=="string"&&!l.test(b)&&(b=b.toLowerCase(),d=b,g=w),g("parentNode",b,f,a,d,c)},"~":function(a,b,c){var d,f=e++,g=x;typeof b=="string"&&!l.test(b)&&(b=b.toLowerCase(),d=b,g=w),g("previousSibling",b,f,a,d,c)}},find:{ID:function(a,b,c){if(typeof b.getElementById!="undefined"&&!c){var d=b.getElementById(a[1]);return d&&d.parentNode?[d]:[]}},NAME:function(a,b){if(typeof b.getElementsByName!="undefined"){var c=[],d=b.getElementsByName(a[1]);for(var e=0,f=d.length;e<f;e++)d[e].getAttribute("name")===a[1]&&c.push(d[e]);return c.length===0?null:c}},TAG:function(a,b){if(typeof b.getElementsByTagName!="undefined")return b.getElementsByTagName(a[1])}},preFilter:{CLASS:function(a,b,c,d,e,f){a=" "+a[1].replace(j,"")+" ";if(f)return a;for(var g=0,h;(h=b[g])!=null;g++)h&&(e^(h.className&&(" "+h.className+" ").replace(/[\t\n\r]/g," ").indexOf(a)>=0)?c||d.push(h):c&&(b[g]=!1));return!1},ID:function(a){return a[1].replace(j,"")},TAG:function(a,b){return a[1].replace(j,"").toLowerCase()},CHILD:function(a){if(a[1]==="nth"){a[2]||m.error(a[0]),a[2]=a[2].replace(/^\+|\s*/g,"");var b=/(-?)(\d*)(?:n([+\-]?\d*))?/.exec(a[2]==="even"&&"2n"||a[2]==="odd"&&"2n+1"||!/\D/.test(a[2])&&"0n+"+a[2]||a[2]);a[2]=b[1]+(b[2]||1)-0,a[3]=b[3]-0}else a[2]&&m.error(a[0]);a[0]=e++;return a},ATTR:function(a,b,c,d,e,f){var g=a[1]=a[1].replace(j,"");!f&&o.attrMap[g]&&(a[1]=o.attrMap[g]),a[4]=(a[4]||a[5]||"").replace(j,""),a[2]==="~="&&(a[4]=" "+a[4]+" ");return a},PSEUDO:function(b,c,d,e,f){if(b[1]==="not")if((a.exec(b[3])||"").length>1||/^\w/.test(b[3]))b[3]=m(b[3],null,null,c);else{var g=m.filter(b[3],c,d,!0^f);d||e.push.apply(e,g);return!1}else if(o.match.POS.test(b[0])||o.match.CHILD.test(b[0]))return!0;return b},POS:function(a){a.unshift(!0);return a}},filters:{enabled:function(a){return a.disabled===!1&&a.type!=="hidden"},disabled:function(a){return a.disabled===!0},checked:function(a){return a.checked===!0},selected:function(a){a.parentNode&&a.parentNode.selectedIndex;return a.selected===!0},parent:function(a){return!!a.firstChild},empty:function(a){return!a.firstChild},has:function(a,b,c){return!!m(c[3],a).length},header:function(a){return/h\d/i.test(a.nodeName)},text:function(a){var b=a.getAttribute("type"),c=a.type;return a.nodeName.toLowerCase()==="input"&&"text"===c&&(b===c||b===null)},radio:function(a){return a.nodeName.toLowerCase()==="input"&&"radio"===a.type},checkbox:function(a){return a.nodeName.toLowerCase()==="input"&&"checkbox"===a.type},file:function(a){return a.nodeName.toLowerCase()==="input"&&"file"===a.type},password:function(a){return a.nodeName.toLowerCase()==="input"&&"password"===a.type},submit:function(a){var b=a.nodeName.toLowerCase();return(b==="input"||b==="button")&&"submit"===a.type},image:function(a){return a.nodeName.toLowerCase()==="input"&&"image"===a.type},reset:function(a){var b=a.nodeName.toLowerCase();return(b==="input"||b==="button")&&"reset"===a.type},button:function(a){var b=a.nodeName.toLowerCase();return b==="input"&&"button"===a.type||b==="button"},input:function(a){return/input|select|textarea|button/i.test(a.nodeName)},focus:function(a){return a===a.ownerDocument.activeElement}},setFilters:{first:function(a,b){return b===0},last:function(a,b,c,d){return b===d.length-1},even:function(a,b){return b%2===0},odd:function(a,b){return b%2===1},lt:function(a,b,c){return b<c[3]-0},gt:function(a,b,c){return b>c[3]-0},nth:function(a,b,c){return c[3]-0===b},eq:function(a,b,c){return c[3]-0===b}},filter:{PSEUDO:function(a,b,c,d){var e=b[1],f=o.filters[e];if(f)return f(a,c,b,d);if(e==="contains")return(a.textContent||a.innerText||n([a])||"").indexOf(b[3])>=0;if(e==="not"){var g=b[3];for(var h=0,i=g.length;h<i;h++)if(g[h]===a)return!1;return!0}m.error(e)},CHILD:function(a,b){var c,e,f,g,h,i,j,k=b[1],l=a;switch(k){case"only":case"first":while(l=l.previousSibling)if(l.nodeType===1)return!1;if(k==="first")return!0;l=a;case"last":while(l=l.nextSibling)if(l.nodeType===1)return!1;return!0;case"nth":c=b[2],e=b[3];if(c===1&&e===0)return!0;f=b[0],g=a.parentNode;if(g&&(g[d]!==f||!a.nodeIndex)){i=0;for(l=g.firstChild;l;l=l.nextSibling)l.nodeType===1&&(l.nodeIndex=++i);g[d]=f}j=a.nodeIndex-e;return c===0?j===0:j%c===0&&j/c>=0}},ID:function(a,b){return a.nodeType===1&&a.getAttribute("id")===b},TAG:function(a,b){return b==="*"&&a.nodeType===1||!!a.nodeName&&a.nodeName.toLowerCase()===b},CLASS:function(a,b){return(" "+(a.className||a.getAttribute("class"))+" ").indexOf(b)>-1},ATTR:function(a,b){var c=b[1],d=m.attr?m.attr(a,c):o.attrHandle[c]?o.attrHandle[c](a):a[c]!=null?a[c]:a.getAttribute(c),e=d+"",f=b[2],g=b[4];return d==null?f==="!=":!f&&m.attr?d!=null:f==="="?e===g:f==="*="?e.indexOf(g)>=0:f==="~="?(" "+e+" ").indexOf(g)>=0:g?f==="!="?e!==g:f==="^="?e.indexOf(g)===0:f==="$="?e.substr(e.length-g.length)===g:f==="|="?e===g||e.substr(0,g.length+1)===g+"-":!1:e&&d!==!1},POS:function(a,b,c,d){var e=b[2],f=o.setFilters[e];if(f)return f(a,c,b,d)}}},p=o.match.POS,q=function(a,b){return"\\"+(b-0+1)};for(var r in o.match)o.match[r]=new RegExp(o.match[r].source+/(?![^\[]*\])(?![^\(]*\))/.source),o.leftMatch[r]=new RegExp(/(^(?:.|\r|\n)*?)/.source+o.match[r].source.replace(/\\(\d+)/g,q));var s=function(a,b){a=Array.prototype.slice.call(a,0);if(b){b.push.apply(b,a);return b}return a};try{Array.prototype.slice.call(c.documentElement.childNodes,0)[0].nodeType}catch(t){s=function(a,b){var c=0,d=b||[];if(g.call(a)==="[object Array]")Array.prototype.push.apply(d,a);else if(typeof a.length=="number")for(var e=a.length;c<e;c++)d.push(a[c]);else for(;a[c];c++)d.push(a[c]);return d}}var u,v;c.documentElement.compareDocumentPosition?u=function(a,b){if(a===b){h=!0;return 0}if(!a.compareDocumentPosition||!b.compareDocumentPosition)return a.compareDocumentPosition?-1:1;return a.compareDocumentPosition(b)&4?-1:1}:(u=function(a,b){if(a===b){h=!0;return 0}if(a.sourceIndex&&b.sourceIndex)return a.sourceIndex-b.sourceIndex;var c,d,e=[],f=[],g=a.parentNode,i=b.parentNode,j=g;if(g===i)return v(a,b);if(!g)return-1;if(!i)return 1;while(j)e.unshift(j),j=j.parentNode;j=i;while(j)f.unshift(j),j=j.parentNode;c=e.length,d=f.length;for(var k=0;k<c&&k<d;k++)if(e[k]!==f[k])return v(e[k],f[k]);return k===c?v(a,f[k],-1):v(e[k],b,1)},v=function(a,b,c){if(a===b)return c;var d=a.nextSibling;while(d){if(d===b)return-1;d=d.nextSibling}return 1}),function(){var a=c.createElement("div"),d="script"+(new Date).getTime(),e=c.documentElement;a.innerHTML="<a name='"+d+"'/>",e.insertBefore(a,e.firstChild),c.getElementById(d)&&(o.find.ID=function(a,c,d){if(typeof c.getElementById!="undefined"&&!d){var e=c.getElementById(a[1]);return e?e.id===a[1]||typeof e.getAttributeNode!="undefined"&&e.getAttributeNode("id").nodeValue===a[1]?[e]:b:[]}},o.filter.ID=function(a,b){var c=typeof a.getAttributeNode!="undefined"&&a.getAttributeNode("id");return a.nodeType===1&&c&&c.nodeValue===b}),e.removeChild(a),e=a=null}(),function(){var a=c.createElement("div");a.appendChild(c.createComment("")),a.getElementsByTagName("*").length>0&&(o.find.TAG=function(a,b){var c=b.getElementsByTagName(a[1]);if(a[1]==="*"){var d=[];for(var e=0;c[e];e++)c[e].nodeType===1&&d.push(c[e]);c=d}return c}),a.innerHTML="<a href='#'></a>",a.firstChild&&typeof a.firstChild.getAttribute!="undefined"&&a.firstChild.getAttribute("href")!=="#"&&(o.attrHandle.href=function(a){return a.getAttribute("href",2)}),a=null}(),c.querySelectorAll&&function(){var a=m,b=c.createElement("div"),d="__sizzle__";b.innerHTML="<p class='TEST'></p>";if(!b.querySelectorAll||b.querySelectorAll(".TEST").length!==0){m=function(b,e,f,g){e=e||c;if(!g&&!m.isXML(e)){var h=/^(\w+$)|^\.([\w\-]+$)|^#([\w\-]+$)/.exec(b);if(h&&(e.nodeType===1||e.nodeType===9)){if(h[1])return s(e.getElementsByTagName(b),f);if(h[2]&&o.find.CLASS&&e.getElementsByClassName)return s(e.getElementsByClassName(h[2]),f)}if(e.nodeType===9){if(b==="body"&&e.body)return s([e.body],f);if(h&&h[3]){var i=e.getElementById(h[3]);if(!i||!i.parentNode)return s([],f);if(i.id===h[3])return s([i],f)}try{return s(e.querySelectorAll(b),f)}catch(j){}}else if(e.nodeType===1&&e.nodeName.toLowerCase()!=="object"){var k=e,l=e.getAttribute("id"),n=l||d,p=e.parentNode,q=/^\s*[+~]/.test(b);l?n=n.replace(/'/g,"\\$&"):e.setAttribute("id",n),q&&p&&(e=e.parentNode);try{if(!q||p)return s(e.querySelectorAll("[id='"+n+"'] "+b),f)}catch(r){}finally{l||k.removeAttribute("id")}}}return a(b,e,f,g)};for(var e in a)m[e]=a[e];b=null}}(),function(){var a=c.documentElement,b=a.matchesSelector||a.mozMatchesSelector||a.webkitMatchesSelector||a.msMatchesSelector;if(b){var d=!b.call(c.createElement("div"),"div"),e=!1;try{b.call(c.documentElement,"[test!='']:sizzle")}catch(f){e=!0}m.matchesSelector=function(a,c){c=c.replace(/\=\s*([^'"\]]*)\s*\]/g,"='$1']");if(!m.isXML(a))try{if(e||!o.match.PSEUDO.test(c)&&!/!=/.test(c)){var f=b.call(a,c);if(f||!d||a.document&&a.document.nodeType!==11)return f}}catch(g){}return m(c,null,null,[a]).length>0}}}(),function(){var a=c.createElement("div");a.innerHTML="<div class='test e'></div><div class='test'></div>";if(!!a.getElementsByClassName&&a.getElementsByClassName("e").length!==0){a.lastChild.className="e";if(a.getElementsByClassName("e").length===1)return;o.order.splice(1,0,"CLASS"),o.find.CLASS=function(a,b,c){if(typeof b.getElementsByClassName!="undefined"&&!c)return b.getElementsByClassName(a[1])},a=null}}(),c.documentElement.contains?m.contains=function(a,b){return a!==b&&(a.contains?a.contains(b):!0)}:c.documentElement.compareDocumentPosition?m.contains=function(a,b){return!!(a.compareDocumentPosition(b)&16)}:m.contains=function(){return!1},m.isXML=function(a){var b=(a?a.ownerDocument||a:0).documentElement;return b?b.nodeName!=="HTML":!1};var y=function(a,b,c){var d,e=[],f="",g=b.nodeType?[b]:b;while(d=o.match.PSEUDO.exec(a))f+=d[0],a=a.replace(o.match.PSEUDO,"");a=o.relative[a]?a+"*":a;for(var h=0,i=g.length;h<i;h++)m(a,g[h],e,c);return m.filter(f,e)};m.attr=f.attr,m.selectors.attrMap={},f.find=m,f.expr=m.selectors,f.expr[":"]=f.expr.filters,f.unique=m.uniqueSort,f.text=m.getText,f.isXMLDoc=m.isXML,f.contains=m.contains}();var L=/Until$/,M=/^(?:parents|prevUntil|prevAll)/,N=/,/,O=/^.[^:#\[\.,]*$/,P=Array.prototype.slice,Q=f.expr.match.POS,R={children:!0,contents:!0,next:!0,prev:!0};f.fn.extend({find:function(a){var b=this,c,d;if(typeof a!="string")return f(a).filter(function(){for(c=0,d=b.length;c<d;c++)if(f.contains(b[c],this))return!0});var e=this.pushStack("","find",a),g,h,i;for(c=0,d=this.length;c<d;c++){g=e.length,f.find(a,this[c],e);if(c>0)for(h=g;h<e.length;h++)for(i=0;i<g;i++)if(e[i]===e[h]){e.splice(h--,1);break}}return e},has:function(a){var b=f(a);return this.filter(function(){for(var a=0,c=b.length;a<c;a++)if(f.contains(this,b[a]))return!0})},not:function(a){return this.pushStack(T(this,a,!1),"not",a)},filter:function(a){return this.pushStack(T(this,a,!0),"filter",a)},is:function(a){return!!a&&(typeof a=="string"?Q.test(a)?f(a,this.context).index(this[0])>=0:f.filter(a,this).length>0:this.filter(a).length>0)},closest:function(a,b){var c=[],d,e,g=this[0];if(f.isArray(a)){var h=1;while(g&&g.ownerDocument&&g!==b){for(d=0;d<a.length;d++)f(g).is(a[d])&&c.push({selector:a[d],elem:g,level:h});g=g.parentNode,h++}return c}var i=Q.test(a)||typeof a!="string"?f(a,b||this.context):0;for(d=0,e=this.length;d<e;d++){g=this[d];while(g){if(i?i.index(g)>-1:f.find.matchesSelector(g,a)){c.push(g);break}g=g.parentNode;if(!g||!g.ownerDocument||g===b||g.nodeType===11)break}}c=c.length>1?f.unique(c):c;return this.pushStack(c,"closest",a)},index:function(a){if(!a)return this[0]&&this[0].parentNode?this.prevAll().length:-1;if(typeof a=="string")return f.inArray(this[0],f(a));return f.inArray(a.jquery?a[0]:a,this)},add:function(a,b){var c=typeof a=="string"?f(a,b):f.makeArray(a&&a.nodeType?[a]:a),d=f.merge(this.get(),c);return this.pushStack(S(c[0])||S(d[0])?d:f.unique(d))},andSelf:function(){return this.add(this.prevObject)}}),f.each({parent:function(a){var b=a.parentNode;return b&&b.nodeType!==11?b:null},parents:function(a){return f.dir(a,"parentNode")},parentsUntil:function(a,b,c){return f.dir(a,"parentNode",c)},next:function(a){return f.nth(a,2,"nextSibling")},prev:function(a){return f.nth(a,2,"previousSibling")},nextAll:function(a){return f.dir(a,"nextSibling")},prevAll:function(a){return f.dir(a,"previousSibling")},nextUntil:function(a,b,c){return f.dir(a,"nextSibling",c)},prevUntil:function(a,b,c){return f.dir(a,"previousSibling",c)},siblings:function(a){return f.sibling(a.parentNode.firstChild,a)},children:function(a){return f.sibling(a.firstChild)},contents:function(a){return f.nodeName(a,"iframe")?a.contentDocument||a.contentWindow.document:f.makeArray(a.childNodes)}},function(a,b){f.fn[a]=function(c,d){var e=f.map(this,b,c);L.test(a)||(d=c),d&&typeof d=="string"&&(e=f.filter(d,e)),e=this.length>1&&!R[a]?f.unique(e):e,(this.length>1||N.test(d))&&M.test(a)&&(e=e.reverse());return this.pushStack(e,a,P.call(arguments).join(","))}}),f.extend({filter:function(a,b,c){c&&(a=":not("+a+")");return b.length===1?f.find.matchesSelector(b[0],a)?[b[0]]:[]:f.find.matches(a,b)},dir:function(a,c,d){var e=[],g=a[c];while(g&&g.nodeType!==9&&(d===b||g.nodeType!==1||!f(g).is(d)))g.nodeType===1&&e.push(g),g=g[c];return e},nth:function(a,b,c,d){b=b||1;var e=0;for(;a;a=a[c])if(a.nodeType===1&&++e===b)break;return a},sibling:function(a,b){var c=[];for(;a;a=a.nextSibling)a.nodeType===1&&a!==b&&c.push(a);return c}});var V="abbr|article|aside|audio|canvas|datalist|details|figcaption|figure|footer|header|hgroup|mark|meter|nav|output|progress|section|summary|time|video",W=/ jQuery\d+="(?:\d+|null)"/g,X=/^\s+/,Y=/<(?!area|br|col|embed|hr|img|input|link|meta|param)(([\w:]+)[^>]*)\/>/ig,Z=/<([\w:]+)/,$=/<tbody/i,_=/<|&#?\w+;/,ba=/<(?:script|style)/i,bb=/<(?:script|object|embed|option|style)/i,bc=new RegExp("<(?:"+V+")","i"),bd=/checked\s*(?:[^=]|=\s*.checked.)/i,be=/\/(java|ecma)script/i,bf=/^\s*<!(?:\[CDATA\[|\-\-)/,bg={option:[1,"<select multiple='multiple'>","</select>"],legend:[1,"<fieldset>","</fieldset>"],thead:[1,"<table>","</table>"],tr:[2,"<table><tbody>","</tbody></table>"],td:[3,"<table><tbody><tr>","</tr></tbody></table>"],col:[2,"<table><tbody></tbody><colgroup>","</colgroup></table>"],area:[1,"<map>","</map>"],_default:[0,"",""]},bh=U(c);bg.optgroup=bg.option,bg.tbody=bg.tfoot=bg.colgroup=bg.caption=bg.thead,bg.th=bg.td,f.support.htmlSerialize||(bg._default=[1,"div<div>","</div>"]),f.fn.extend({text:function(a){if(f.isFunction(a))return this.each(function(b){var c=f(this);c.text(a.call(this,b,c.text()))});if(typeof a!="object"&&a!==b)return this.empty().append((this[0]&&this[0].ownerDocument||c).createTextNode(a));return f.text(this)},wrapAll:function(a){if(f.isFunction(a))return this.each(function(b){f(this).wrapAll(a.call(this,b))});if(this[0]){var b=f(a,this[0].ownerDocument).eq(0).clone(!0);this[0].parentNode&&b.insertBefore(this[0]),b.map(function(){var a=this;while(a.firstChild&&a.firstChild.nodeType===1)a=a.firstChild;return a}).append(this)}return this},wrapInner:function(a){if(f.isFunction(a))return this.each(function(b){f(this).wrapInner(a.call(this,b))});return this.each(function(){var b=f(this),c=b.contents();c.length?c.wrapAll(a):b.append(a)})},wrap:function(a){var b=f.isFunction(a);return this.each(function(c){f(this).wrapAll(b?a.call(this,c):a)})},unwrap:function(){return this.parent().each(function(){f.nodeName(this,"body")||f(this).replaceWith(this.childNodes)}).end()},append:function(){return this.domManip(arguments,!0,function(a){this.nodeType===1&&this.appendChild(a)})},prepend:function(){return this.domManip(arguments,!0,function(a){this.nodeType===1&&this.insertBefore(a,this.firstChild)})},before:function(){if(this[0]&&this[0].parentNode)return this.domManip(arguments,!1,function(a){this.parentNode.insertBefore(a,this)});if(arguments.length){var a=f.clean(arguments);a.push.apply(a,this.toArray());return this.pushStack(a,"before",arguments)}},after:function(){if(this[0]&&this[0].parentNode)return this.domManip(arguments,!1,function(a){this.parentNode.insertBefore(a,this.nextSibling)});if(arguments.length){var a=this.pushStack(this,"after",arguments);a.push.apply(a,f.clean(arguments));return a}},remove:function(a,b){for(var c=0,d;(d=this[c])!=null;c++)if(!a||f.filter(a,[d]).length)!b&&d.nodeType===1&&(f.cleanData(d.getElementsByTagName("*")),f.cleanData([d])),d.parentNode&&d.parentNode.removeChild(d);return this},empty:function()
{for(var a=0,b;(b=this[a])!=null;a++){b.nodeType===1&&f.cleanData(b.getElementsByTagName("*"));while(b.firstChild)b.removeChild(b.firstChild)}return this},clone:function(a,b){a=a==null?!1:a,b=b==null?a:b;return this.map(function(){return f.clone(this,a,b)})},html:function(a){if(a===b)return this[0]&&this[0].nodeType===1?this[0].innerHTML.replace(W,""):null;if(typeof a=="string"&&!ba.test(a)&&(f.support.leadingWhitespace||!X.test(a))&&!bg[(Z.exec(a)||["",""])[1].toLowerCase()]){a=a.replace(Y,"<$1></$2>");try{for(var c=0,d=this.length;c<d;c++)this[c].nodeType===1&&(f.cleanData(this[c].getElementsByTagName("*")),this[c].innerHTML=a)}catch(e){this.empty().append(a)}}else f.isFunction(a)?this.each(function(b){var c=f(this);c.html(a.call(this,b,c.html()))}):this.empty().append(a);return this},replaceWith:function(a){if(this[0]&&this[0].parentNode){if(f.isFunction(a))return this.each(function(b){var c=f(this),d=c.html();c.replaceWith(a.call(this,b,d))});typeof a!="string"&&(a=f(a).detach());return this.each(function(){var b=this.nextSibling,c=this.parentNode;f(this).remove(),b?f(b).before(a):f(c).append(a)})}return this.length?this.pushStack(f(f.isFunction(a)?a():a),"replaceWith",a):this},detach:function(a){return this.remove(a,!0)},domManip:function(a,c,d){var e,g,h,i,j=a[0],k=[];if(!f.support.checkClone&&arguments.length===3&&typeof j=="string"&&bd.test(j))return this.each(function(){f(this).domManip(a,c,d,!0)});if(f.isFunction(j))return this.each(function(e){var g=f(this);a[0]=j.call(this,e,c?g.html():b),g.domManip(a,c,d)});if(this[0]){i=j&&j.parentNode,f.support.parentNode&&i&&i.nodeType===11&&i.childNodes.length===this.length?e={fragment:i}:e=f.buildFragment(a,this,k),h=e.fragment,h.childNodes.length===1?g=h=h.firstChild:g=h.firstChild;if(g){c=c&&f.nodeName(g,"tr");for(var l=0,m=this.length,n=m-1;l<m;l++)d.call(c?bi(this[l],g):this[l],e.cacheable||m>1&&l<n?f.clone(h,!0,!0):h)}k.length&&f.each(k,bp)}return this}}),f.buildFragment=function(a,b,d){var e,g,h,i,j=a[0];b&&b[0]&&(i=b[0].ownerDocument||b[0]),i.createDocumentFragment||(i=c),a.length===1&&typeof j=="string"&&j.length<512&&i===c&&j.charAt(0)==="<"&&!bb.test(j)&&(f.support.checkClone||!bd.test(j))&&(f.support.html5Clone||!bc.test(j))&&(g=!0,h=f.fragments[j],h&&h!==1&&(e=h)),e||(e=i.createDocumentFragment(),f.clean(a,i,e,d)),g&&(f.fragments[j]=h?e:1);return{fragment:e,cacheable:g}},f.fragments={},f.each({appendTo:"append",prependTo:"prepend",insertBefore:"before",insertAfter:"after",replaceAll:"replaceWith"},function(a,b){f.fn[a]=function(c){var d=[],e=f(c),g=this.length===1&&this[0].parentNode;if(g&&g.nodeType===11&&g.childNodes.length===1&&e.length===1){e[b](this[0]);return this}for(var h=0,i=e.length;h<i;h++){var j=(h>0?this.clone(!0):this).get();f(e[h])[b](j),d=d.concat(j)}return this.pushStack(d,a,e.selector)}}),f.extend({clone:function(a,b,c){var d,e,g,h=f.support.html5Clone||!bc.test("<"+a.nodeName)?a.cloneNode(!0):bo(a);if((!f.support.noCloneEvent||!f.support.noCloneChecked)&&(a.nodeType===1||a.nodeType===11)&&!f.isXMLDoc(a)){bk(a,h),d=bl(a),e=bl(h);for(g=0;d[g];++g)e[g]&&bk(d[g],e[g])}if(b){bj(a,h);if(c){d=bl(a),e=bl(h);for(g=0;d[g];++g)bj(d[g],e[g])}}d=e=null;return h},clean:function(a,b,d,e){var g;b=b||c,typeof b.createElement=="undefined"&&(b=b.ownerDocument||b[0]&&b[0].ownerDocument||c);var h=[],i;for(var j=0,k;(k=a[j])!=null;j++){typeof k=="number"&&(k+="");if(!k)continue;if(typeof k=="string")if(!_.test(k))k=b.createTextNode(k);else{k=k.replace(Y,"<$1></$2>");var l=(Z.exec(k)||["",""])[1].toLowerCase(),m=bg[l]||bg._default,n=m[0],o=b.createElement("div");b===c?bh.appendChild(o):U(b).appendChild(o),o.innerHTML=m[1]+k+m[2];while(n--)o=o.lastChild;if(!f.support.tbody){var p=$.test(k),q=l==="table"&&!p?o.firstChild&&o.firstChild.childNodes:m[1]==="<table>"&&!p?o.childNodes:[];for(i=q.length-1;i>=0;--i)f.nodeName(q[i],"tbody")&&!q[i].childNodes.length&&q[i].parentNode.removeChild(q[i])}!f.support.leadingWhitespace&&X.test(k)&&o.insertBefore(b.createTextNode(X.exec(k)[0]),o.firstChild),k=o.childNodes}var r;if(!f.support.appendChecked)if(k[0]&&typeof (r=k.length)=="number")for(i=0;i<r;i++)bn(k[i]);else bn(k);k.nodeType?h.push(k):h=f.merge(h,k)}if(d){g=function(a){return!a.type||be.test(a.type)};for(j=0;h[j];j++)if(e&&f.nodeName(h[j],"script")&&(!h[j].type||h[j].type.toLowerCase()==="text/javascript"))e.push(h[j].parentNode?h[j].parentNode.removeChild(h[j]):h[j]);else{if(h[j].nodeType===1){var s=f.grep(h[j].getElementsByTagName("script"),g);h.splice.apply(h,[j+1,0].concat(s))}d.appendChild(h[j])}}return h},cleanData:function(a){var b,c,d=f.cache,e=f.event.special,g=f.support.deleteExpando;for(var h=0,i;(i=a[h])!=null;h++){if(i.nodeName&&f.noData[i.nodeName.toLowerCase()])continue;c=i[f.expando];if(c){b=d[c];if(b&&b.events){for(var j in b.events)e[j]?f.event.remove(i,j):f.removeEvent(i,j,b.handle);b.handle&&(b.handle.elem=null)}g?delete i[f.expando]:i.removeAttribute&&i.removeAttribute(f.expando),delete d[c]}}}});var bq=/alpha\([^)]*\)/i,br=/opacity=([^)]*)/,bs=/([A-Z]|^ms)/g,bt=/^-?\d+(?:px)?$/i,bu=/^-?\d/,bv=/^([\-+])=([\-+.\de]+)/,bw={position:"absolute",visibility:"hidden",display:"block"},bx=["Left","Right"],by=["Top","Bottom"],bz,bA,bB;f.fn.css=function(a,c){if(arguments.length===2&&c===b)return this;return f.access(this,a,c,!0,function(a,c,d){return d!==b?f.style(a,c,d):f.css(a,c)})},f.extend({cssHooks:{opacity:{get:function(a,b){if(b){var c=bz(a,"opacity","opacity");return c===""?"1":c}return a.style.opacity}}},cssNumber:{fillOpacity:!0,fontWeight:!0,lineHeight:!0,opacity:!0,orphans:!0,widows:!0,zIndex:!0,zoom:!0},cssProps:{"float":f.support.cssFloat?"cssFloat":"styleFloat"},style:function(a,c,d,e){if(!!a&&a.nodeType!==3&&a.nodeType!==8&&!!a.style){var g,h,i=f.camelCase(c),j=a.style,k=f.cssHooks[i];c=f.cssProps[i]||i;if(d===b){if(k&&"get"in k&&(g=k.get(a,!1,e))!==b)return g;return j[c]}h=typeof d,h==="string"&&(g=bv.exec(d))&&(d=+(g[1]+1)*+g[2]+parseFloat(f.css(a,c)),h="number");if(d==null||h==="number"&&isNaN(d))return;h==="number"&&!f.cssNumber[i]&&(d+="px");if(!k||!("set"in k)||(d=k.set(a,d))!==b)try{j[c]=d}catch(l){}}},css:function(a,c,d){var e,g;c=f.camelCase(c),g=f.cssHooks[c],c=f.cssProps[c]||c,c==="cssFloat"&&(c="float");if(g&&"get"in g&&(e=g.get(a,!0,d))!==b)return e;if(bz)return bz(a,c)},swap:function(a,b,c){var d={};for(var e in b)d[e]=a.style[e],a.style[e]=b[e];c.call(a);for(e in b)a.style[e]=d[e]}}),f.curCSS=f.css,f.each(["height","width"],function(a,b){f.cssHooks[b]={get:function(a,c,d){var e;if(c){if(a.offsetWidth!==0)return bC(a,b,d);f.swap(a,bw,function(){e=bC(a,b,d)});return e}},set:function(a,b){if(!bt.test(b))return b;b=parseFloat(b);if(b>=0)return b+"px"}}}),f.support.opacity||(f.cssHooks.opacity={get:function(a,b){return br.test((b&&a.currentStyle?a.currentStyle.filter:a.style.filter)||"")?parseFloat(RegExp.$1)/100+"":b?"1":""},set:function(a,b){var c=a.style,d=a.currentStyle,e=f.isNumeric(b)?"alpha(opacity="+b*100+")":"",g=d&&d.filter||c.filter||"";c.zoom=1;if(b>=1&&f.trim(g.replace(bq,""))===""){c.removeAttribute("filter");if(d&&!d.filter)return}c.filter=bq.test(g)?g.replace(bq,e):g+" "+e}}),f(function(){f.support.reliableMarginRight||(f.cssHooks.marginRight={get:function(a,b){var c;f.swap(a,{display:"inline-block"},function(){b?c=bz(a,"margin-right","marginRight"):c=a.style.marginRight});return c}})}),c.defaultView&&c.defaultView.getComputedStyle&&(bA=function(a,b){var c,d,e;b=b.replace(bs,"-$1").toLowerCase(),(d=a.ownerDocument.defaultView)&&(e=d.getComputedStyle(a,null))&&(c=e.getPropertyValue(b),c===""&&!f.contains(a.ownerDocument.documentElement,a)&&(c=f.style(a,b)));return c}),c.documentElement.currentStyle&&(bB=function(a,b){var c,d,e,f=a.currentStyle&&a.currentStyle[b],g=a.style;f===null&&g&&(e=g[b])&&(f=e),!bt.test(f)&&bu.test(f)&&(c=g.left,d=a.runtimeStyle&&a.runtimeStyle.left,d&&(a.runtimeStyle.left=a.currentStyle.left),g.left=b==="fontSize"?"1em":f||0,f=g.pixelLeft+"px",g.left=c,d&&(a.runtimeStyle.left=d));return f===""?"auto":f}),bz=bA||bB,f.expr&&f.expr.filters&&(f.expr.filters.hidden=function(a){var b=a.offsetWidth,c=a.offsetHeight;return b===0&&c===0||!f.support.reliableHiddenOffsets&&(a.style&&a.style.display||f.css(a,"display"))==="none"},f.expr.filters.visible=function(a){return!f.expr.filters.hidden(a)});var bD=/%20/g,bE=/\[\]$/,bF=/\r?\n/g,bG=/#.*$/,bH=/^(.*?):[ \t]*([^\r\n]*)\r?$/mg,bI=/^(?:color|date|datetime|datetime-local|email|hidden|month|number|password|range|search|tel|text|time|url|week)$/i,bJ=/^(?:about|app|app\-storage|.+\-extension|file|res|widget):$/,bK=/^(?:GET|HEAD)$/,bL=/^\/\//,bM=/\?/,bN=/<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi,bO=/^(?:select|textarea)/i,bP=/\s+/,bQ=/([?&])_=[^&]*/,bR=/^([\w\+\.\-]+:)(?:\/\/([^\/?#:]*)(?::(\d+))?)?/,bS=f.fn.load,bT={},bU={},bV,bW,bX=["*/"]+["*"];try{bV=e.href}catch(bY){bV=c.createElement("a"),bV.href="",bV=bV.href}bW=bR.exec(bV.toLowerCase())||[],f.fn.extend({load:function(a,c,d){if(typeof a!="string"&&bS)return bS.apply(this,arguments);if(!this.length)return this;var e=a.indexOf(" ");if(e>=0){var g=a.slice(e,a.length);a=a.slice(0,e)}var h="GET";c&&(f.isFunction(c)?(d=c,c=b):typeof c=="object"&&(c=f.param(c,f.ajaxSettings.traditional),h="POST"));var i=this;f.ajax({url:a,type:h,dataType:"html",data:c,complete:function(a,b,c){c=a.responseText,a.isResolved()&&(a.done(function(a){c=a}),i.html(g?f("<div>").append(c.replace(bN,"")).find(g):c)),d&&i.each(d,[c,b,a])}});return this},serialize:function(){return f.param(this.serializeArray())},serializeArray:function(){return this.map(function(){return this.elements?f.makeArray(this.elements):this}).filter(function(){return this.name&&!this.disabled&&(this.checked||bO.test(this.nodeName)||bI.test(this.type))}).map(function(a,b){var c=f(this).val();return c==null?null:f.isArray(c)?f.map(c,function(a,c){return{name:b.name,value:a.replace(bF,"\r\n")}}):{name:b.name,value:c.replace(bF,"\r\n")}}).get()}}),f.each("ajaxStart ajaxStop ajaxComplete ajaxError ajaxSuccess ajaxSend".split(" "),function(a,b){f.fn[b]=function(a){return this.on(b,a)}}),f.each(["get","post"],function(a,c){f[c]=function(a,d,e,g){f.isFunction(d)&&(g=g||e,e=d,d=b);return f.ajax({type:c,url:a,data:d,success:e,dataType:g})}}),f.extend({getScript:function(a,c){return f.get(a,b,c,"script")},getJSON:function(a,b,c){return f.get(a,b,c,"json")},ajaxSetup:function(a,b){b?b_(a,f.ajaxSettings):(b=a,a=f.ajaxSettings),b_(a,b);return a},ajaxSettings:{url:bV,isLocal:bJ.test(bW[1]),global:!0,type:"GET",contentType:"application/x-www-form-urlencoded",processData:!0,async:!0,accepts:{xml:"application/xml, text/xml",html:"text/html",text:"text/plain",json:"application/json, text/javascript","*":bX},contents:{xml:/xml/,html:/html/,json:/json/},responseFields:{xml:"responseXML",text:"responseText"},converters:{"* text":a.String,"text html":!0,"text json":f.parseJSON,"text xml":f.parseXML},flatOptions:{context:!0,url:!0}},ajaxPrefilter:bZ(bT),ajaxTransport:bZ(bU),ajax:function(a,c){function w(a,c,l,m){if(s!==2){s=2,q&&clearTimeout(q),p=b,n=m||"",v.readyState=a>0?4:0;var o,r,u,w=c,x=l?cb(d,v,l):b,y,z;if(a>=200&&a<300||a===304){if(d.ifModified){if(y=v.getResponseHeader("Last-Modified"))f.lastModified[k]=y;if(z=v.getResponseHeader("Etag"))f.etag[k]=z}if(a===304)w="notmodified",o=!0;else try{r=cc(d,x),w="success",o=!0}catch(A){w="parsererror",u=A}}else{u=w;if(!w||a)w="error",a<0&&(a=0)}v.status=a,v.statusText=""+(c||w),o?h.resolveWith(e,[r,w,v]):h.rejectWith(e,[v,w,u]),v.statusCode(j),j=b,t&&g.trigger("ajax"+(o?"Success":"Error"),[v,d,o?r:u]),i.fireWith(e,[v,w]),t&&(g.trigger("ajaxComplete",[v,d]),--f.active||f.event.trigger("ajaxStop"))}}typeof a=="object"&&(c=a,a=b),c=c||{};var d=f.ajaxSetup({},c),e=d.context||d,g=e!==d&&(e.nodeType||e instanceof f)?f(e):f.event,h=f.Deferred(),i=f.Callbacks("once memory"),j=d.statusCode||{},k,l={},m={},n,o,p,q,r,s=0,t,u,v={readyState:0,setRequestHeader:function(a,b){if(!s){var c=a.toLowerCase();a=m[c]=m[c]||a,l[a]=b}return this},getAllResponseHeaders:function(){return s===2?n:null},getResponseHeader:function(a){var c;if(s===2){if(!o){o={};while(c=bH.exec(n))o[c[1].toLowerCase()]=c[2]}c=o[a.toLowerCase()]}return c===b?null:c},overrideMimeType:function(a){s||(d.mimeType=a);return this},abort:function(a){a=a||"abort",p&&p.abort(a),w(0,a);return this}};h.promise(v),v.success=v.done,v.error=v.fail,v.complete=i.add,v.statusCode=function(a){if(a){var b;if(s<2)for(b in a)j[b]=[j[b],a[b]];else b=a[v.status],v.then(b,b)}return this},d.url=((a||d.url)+"").replace(bG,"").replace(bL,bW[1]+"//"),d.dataTypes=f.trim(d.dataType||"*").toLowerCase().split(bP),d.crossDomain==null&&(r=bR.exec(d.url.toLowerCase()),d.crossDomain=!(!r||r[1]==bW[1]&&r[2]==bW[2]&&(r[3]||(r[1]==="http:"?80:443))==(bW[3]||(bW[1]==="http:"?80:443)))),d.data&&d.processData&&typeof d.data!="string"&&(d.data=f.param(d.data,d.traditional)),b$(bT,d,c,v);if(s===2)return!1;t=d.global,d.type=d.type.toUpperCase(),d.hasContent=!bK.test(d.type),t&&f.active++===0&&f.event.trigger("ajaxStart");if(!d.hasContent){d.data&&(d.url+=(bM.test(d.url)?"&":"?")+d.data,delete d.data),k=d.url;if(d.cache===!1){var x=f.now(),y=d.url.replace(bQ,"$1_="+x);d.url=y+(y===d.url?(bM.test(d.url)?"&":"?")+"_="+x:"")}}(d.data&&d.hasContent&&d.contentType!==!1||c.contentType)&&v.setRequestHeader("Content-Type",d.contentType),d.ifModified&&(k=k||d.url,f.lastModified[k]&&v.setRequestHeader("If-Modified-Since",f.lastModified[k]),f.etag[k]&&v.setRequestHeader("If-None-Match",f.etag[k])),v.setRequestHeader("Accept",d.dataTypes[0]&&d.accepts[d.dataTypes[0]]?d.accepts[d.dataTypes[0]]+(d.dataTypes[0]!=="*"?", "+bX+"; q=0.01":""):d.accepts["*"]);for(u in d.headers)v.setRequestHeader(u,d.headers[u]);if(d.beforeSend&&(d.beforeSend.call(e,v,d)===!1||s===2)){v.abort();return!1}for(u in{success:1,error:1,complete:1})v[u](d[u]);p=b$(bU,d,c,v);if(!p)w(-1,"No Transport");else{v.readyState=1,t&&g.trigger("ajaxSend",[v,d]),d.async&&d.timeout>0&&(q=setTimeout(function(){v.abort("timeout")},d.timeout));try{s=1,p.send(l,w)}catch(z){if(s<2)w(-1,z);else throw z}}return v},param:function(a,c){var d=[],e=function(a,b){b=f.isFunction(b)?b():b,d[d.length]=encodeURIComponent(a)+"="+encodeURIComponent(b)};c===b&&(c=f.ajaxSettings.traditional);if(f.isArray(a)||a.jquery&&!f.isPlainObject(a))f.each(a,function(){e(this.name,this.value)});else for(var g in a)ca(g,a[g],c,e);return d.join("&").replace(bD,"+")}}),f.extend({active:0,lastModified:{},etag:{}});var cd=f.now(),ce=/(\=)\?(&|$)|\?\?/i;f.ajaxSetup({jsonp:"callback",jsonpCallback:function(){return f.expando+"_"+cd++}}),f.ajaxPrefilter("json jsonp",function(b,c,d){var e=b.contentType==="application/x-www-form-urlencoded"&&typeof b.data=="string";if(b.dataTypes[0]==="jsonp"||b.jsonp!==!1&&(ce.test(b.url)||e&&ce.test(b.data))){var g,h=b.jsonpCallback=f.isFunction(b.jsonpCallback)?b.jsonpCallback():b.jsonpCallback,i=a[h],j=b.url,k=b.data,l="$1"+h+"$2";b.jsonp!==!1&&(j=j.replace(ce,l),b.url===j&&(e&&(k=k.replace(ce,l)),b.data===k&&(j+=(/\?/.test(j)?"&":"?")+b.jsonp+"="+h))),b.url=j,b.data=k,a[h]=function(a){g=[a]},d.always(function(){a[h]=i,g&&f.isFunction(i)&&a[h](g[0])}),b.converters["script json"]=function(){g||f.error(h+" was not called");return g[0]},b.dataTypes[0]="json";return"script"}}),f.ajaxSetup({accepts:{script:"text/javascript, application/javascript, application/ecmascript, application/x-ecmascript"},contents:{script:/javascript|ecmascript/},converters:{"text script":function(a){f.globalEval(a);return a}}}),f.ajaxPrefilter("script",function(a){a.cache===b&&(a.cache=!1),a.crossDomain&&(a.type="GET",a.global=!1)}),f.ajaxTransport("script",function(a){if(a.crossDomain){var d,e=c.head||c.getElementsByTagName("head")[0]||c.documentElement;return{send:function(f,g){d=c.createElement("script"),d.async="async",a.scriptCharset&&(d.charset=a.scriptCharset),d.src=a.url,d.onload=d.onreadystatechange=function(a,c){if(c||!d.readyState||/loaded|complete/.test(d.readyState))d.onload=d.onreadystatechange=null,e&&d.parentNode&&e.removeChild(d),d=b,c||g(200,"success")},e.insertBefore(d,e.firstChild)},abort:function(){d&&d.onload(0,1)}}}});var cf=a.ActiveXObject?function(){for(var a in ch)ch[a](0,1)}:!1,cg=0,ch;f.ajaxSettings.xhr=a.ActiveXObject?function(){return!this.isLocal&&ci()||cj()}:ci,function(a){f.extend(f.support,{ajax:!!a,cors:!!a&&"withCredentials"in a})}(f.ajaxSettings.xhr()),f.support.ajax&&f.ajaxTransport(function(c){if(!c.crossDomain||f.support.cors){var d;return{send:function(e,g){var h=c.xhr(),i,j;c.username?h.open(c.type,c.url,c.async,c.username,c.password):h.open(c.type,c.url,c.async);if(c.xhrFields)for(j in c.xhrFields)h[j]=c.xhrFields[j];c.mimeType&&h.overrideMimeType&&h.overrideMimeType(c.mimeType),!c.crossDomain&&!e["X-Requested-With"]&&(e["X-Requested-With"]="XMLHttpRequest");try{for(j in e)h.setRequestHeader(j,e[j])}catch(k){}h.send(c.hasContent&&c.data||null),d=function(a,e){var j,k,l,m,n;try{if(d&&(e||h.readyState===4)){d=b,i&&(h.onreadystatechange=f.noop,cf&&delete ch[i]);if(e)h.readyState!==4&&h.abort();else{j=h.status,l=h.getAllResponseHeaders(),m={},n=h.responseXML,n&&n.documentElement&&(m.xml=n),m.text=h.responseText;try{k=h.statusText}catch(o){k=""}!j&&c.isLocal&&!c.crossDomain?j=m.text?200:404:j===1223&&(j=204)}}}catch(p){e||g(-1,p)}m&&g(j,k,m,l)},!c.async||h.readyState===4?d():(i=++cg,cf&&(ch||(ch={},f(a).unload(cf)),ch[i]=d),h.onreadystatechange=d)},abort:function(){d&&d(0,1)}}}});var ck={},cl,cm,cn=/^(?:toggle|show|hide)$/,co=/^([+\-]=)?([\d+.\-]+)([a-z%]*)$/i,cp,cq=[["height","marginTop","marginBottom","paddingTop","paddingBottom"],["width","marginLeft","marginRight","paddingLeft","paddingRight"],["opacity"]],cr;f.fn.extend({show:function(a,b,c){var d,e;if(a||a===0)return this.animate(cu("show",3),a,b,c);for(var g=0,h=this.length;g<h;g++)d=this[g],d.style&&(e=d.style.display,!f._data(d,"olddisplay")&&e==="none"&&(e=d.style.display=""),e===""&&f.css(d,"display")==="none"&&f._data(d,"olddisplay",cv(d.nodeName)));for(g=0;g<h;g++){d=this[g];if(d.style){e=d.style.display;if(e===""||e==="none")d.style.display=f._data(d,"olddisplay")||""}}return this},hide:function(a,b,c){if(a||a===0)return this.animate(cu("hide",3),a,b,c);var d,e,g=0,h=this.length;for(;g<h;g++)d=this[g],d.style&&(e=f.css(d,"display"),e!=="none"&&!f._data(d,"olddisplay")&&f._data(d,"olddisplay",e));for(g=0;g<h;g++)this[g].style&&(this[g].style.display="none");return this},_toggle:f.fn.toggle,toggle:function(a,b,c){var d=typeof a=="boolean";f.isFunction(a)&&f.isFunction(b)?this._toggle.apply(this,arguments):a==null||d?this.each(function(){var b=d?a:f(this).is(":hidden");f(this)[b?"show":"hide"]()}):this.animate(cu("toggle",3),a,b,c);return this},fadeTo:function(a,b,c,d){return this.filter(":hidden").css("opacity",0).show().end().animate({opacity:b},a,c,d)},animate:function(a,b,c,d){function g(){e.queue===!1&&f._mark(this);var b=f.extend({},e),c=this.nodeType===1,d=c&&f(this).is(":hidden"),g,h,i,j,k,l,m,n,o;b.animatedProperties={};for(i in a){g=f.camelCase(i),i!==g&&(a[g]=a[i],delete a[i]),h=a[g],f.isArray(h)?(b.animatedProperties[g]=h[1],h=a[g]=h[0]):b.animatedProperties[g]=b.specialEasing&&b.specialEasing[g]||b.easing||"swing";if(h==="hide"&&d||h==="show"&&!d)return b.complete.call(this);c&&(g==="height"||g==="width")&&(b.overflow=[this.style.overflow,this.style.overflowX,this.style.overflowY],f.css(this,"display")==="inline"&&f.css(this,"float")==="none"&&(!f.support.inlineBlockNeedsLayout||cv(this.nodeName)==="inline"?this.style.display="inline-block":this.style.zoom=1))}b.overflow!=null&&(this.style.overflow="hidden");for(i in a)j=new f.fx(this,b,i),h=a[i],cn.test(h)?(o=f._data(this,"toggle"+i)||(h==="toggle"?d?"show":"hide":0),o?(f._data(this,"toggle"+i,o==="show"?"hide":"show"),j[o]()):j[h]()):(k=co.exec(h),l=j.cur(),k?(m=parseFloat(k[2]),n=k[3]||(f.cssNumber[i]?"":"px"),n!=="px"&&(f.style(this,i,(m||1)+n),l=(m||1)/j.cur()*l,f.style(this,i,l+n)),k[1]&&(m=(k[1]==="-="?-1:1)*m+l),j.custom(l,m,n)):j.custom(l,h,""));return!0}var e=f.speed(b,c,d);if(f.isEmptyObject(a))return this.each(e.complete,[!1]);a=f.extend({},a);return e.queue===!1?this.each(g):this.queue(e.queue,g)},stop:function(a,c,d){typeof a!="string"&&(d=c,c=a,a=b),c&&a!==!1&&this.queue(a||"fx",[]);return this.each(function(){function h(a,b,c){var e=b[c];f.removeData(a,c,!0),e.stop(d)}var b,c=!1,e=f.timers,g=f._data(this);d||f._unmark(!0,this);if(a==null)for(b in g)g[b]&&g[b].stop&&b.indexOf(".run")===b.length-4&&h(this,g,b);else g[b=a+".run"]&&g[b].stop&&h(this,g,b);for(b=e.length;b--;)e[b].elem===this&&(a==null||e[b].queue===a)&&(d?e[b](!0):e[b].saveState(),c=!0,e.splice(b,1));(!d||!c)&&f.dequeue(this,a)})}}),f.each({slideDown:cu("show",1),slideUp:cu("hide",1),slideToggle:cu("toggle",1),fadeIn:{opacity:"show"},fadeOut:{opacity:"hide"},fadeToggle:{opacity:"toggle"}},function(a,b){f.fn[a]=function(a,c,d){return this.animate(b,a,c,d)}}),f.extend({speed:function(a,b,c){var d=a&&typeof a=="object"?f.extend({},a):{complete:c||!c&&b||f.isFunction(a)&&a,duration:a,easing:c&&b||b&&!f.isFunction(b)&&b};d.duration=f.fx.off?0:typeof d.duration=="number"?d.duration:d.duration in f.fx.speeds?f.fx.speeds[d.duration]:f.fx.speeds._default;if(d.queue==null||d.queue===!0)d.queue="fx";d.old=d.complete,d.complete=function(a){f.isFunction(d.old)&&d.old.call(this),d.queue?f.dequeue(this,d.queue):a!==!1&&f._unmark(this)};return d},easing:{linear:function(a,b,c,d){return c+d*a},swing:function(a,b,c,d){return(-Math.cos(a*Math.PI)/2+.5)*d+c}},timers:[],fx:function(a,b,c){this.options=b,this.elem=a,this.prop=c,b.orig=b.orig||{}}}),f.fx.prototype={update:function(){this.options.step&&this.options.step.call(this.elem,this.now,this),(f.fx.step[this.prop]||f.fx.step._default)(this)},cur:function(){if(this.elem[this.prop]!=null&&(!this.elem.style||this.elem.style[this.prop]==null))return this.elem[this.prop];var a,b=f.css(this.elem,this.prop);return isNaN(a=parseFloat(b))?!b||b==="auto"?0:b:a},custom:function(a,c,d){function h(a){return e.step(a)}var e=this,g=f.fx;this.startTime=cr||cs(),this.end=c,this.now=this.start=a,this.pos=this.state=0,this.unit=d||this.unit||(f.cssNumber[this.prop]?"":"px"),h.queue=this.options.queue,h.elem=this.elem,h.saveState=function(){e.options.hide&&f._data(e.elem,"fxshow"+e.prop)===b&&f._data(e.elem,"fxshow"+e.prop,e.start)},h()&&f.timers.push(h)&&!cp&&(cp=setInterval(g.tick,g.interval))},show:function(){var a=f._data(this.elem,"fxshow"+this.prop);this.options.orig[this.prop]=a||f.style(this.elem,this.prop),this.options.show=!0,a!==b?this.custom(this.cur(),a):this.custom(this.prop==="width"||this.prop==="height"?1:0,this.cur()),f(this.elem).show()},hide:function(){this.options.orig[this.prop]=f._data(this.elem,"fxshow"+this.prop)||f.style(this.elem,this.prop),this.options.hide=!0,this.custom(this.cur(),0)},step:function(a){var b,c,d,e=cr||cs(),g=!0,h=this.elem,i=this.options;if(a||e>=i.duration+this.startTime){this.now=this.end,this.pos=this.state=1,this.update(),i.animatedProperties[this.prop]=!0;for(b in i.animatedProperties)i.animatedProperties[b]!==!0&&(g=!1);if(g){i.overflow!=null&&!f.support.shrinkWrapBlocks&&f.each(["","X","Y"],function(a,b){h.style["overflow"+b]=i.overflow[a]}),i.hide&&f(h).hide();if(i.hide||i.show)for(b in i.animatedProperties)f.style(h,b,i.orig[b]),f.removeData(h,"fxshow"+b,!0),f.removeData(h,"toggle"+b,!0);d=i.complete,d&&(i.complete=!1,d.call(h))}return!1}i.duration==Infinity?this.now=e:(c=e-this.startTime,this.state=c/i.duration,this.pos=f.easing[i.animatedProperties[this.prop]](this.state,c,0,1,i.duration),this.now=this.start+(this.end-this.start)*this.pos),this.update();return!0}},f.extend(f.fx,{tick:function(){var a,b=f.timers,c=0;for(;c<b.length;c++)a=b[c],!a()&&b[c]===a&&b.splice(c--,1);b.length||f.fx.stop()},interval:13,stop:function(){clearInterval(cp),cp=null},speeds:{slow:600,fast:200,_default:400},step:{opacity:function(a){f.style(a.elem,"opacity",a.now)},_default:function(a){a.elem.style&&a.elem.style[a.prop]!=null?a.elem.style[a.prop]=a.now+a.unit:a.elem[a.prop]=a.now}}}),f.each(["width","height"],function(a,b){f.fx.step[b]=function(a){f.style(a.elem,b,Math.max(0,a.now)+a.unit)}}),f.expr&&f.expr.filters&&(f.expr.filters.animated=function(a){return f.grep(f.timers,function(b){return a===b.elem}).length});var cw=/^t(?:able|d|h)$/i,cx=/^(?:body|html)$/i;"getBoundingClientRect"in c.documentElement?f.fn.offset=function(a){var b=this[0],c;if(a)return this.each(function(b){f.offset.setOffset(this,a,b)});if(!b||!b.ownerDocument)return null;if(b===b.ownerDocument.body)return f.offset.bodyOffset(b);try{c=b.getBoundingClientRect()}catch(d){}var e=b.ownerDocument,g=e.documentElement;if(!c||!f.contains(g,b))return c?{top:c.top,left:c.left}:{top:0,left:0};var h=e.body,i=cy(e),j=g.clientTop||h.clientTop||0,k=g.clientLeft||h.clientLeft||0,l=i.pageYOffset||f.support.boxModel&&g.scrollTop||h.scrollTop,m=i.pageXOffset||f.support.boxModel&&g.scrollLeft||h.scrollLeft,n=c.top+l-j,o=c.left+m-k;return{top:n,left:o}}:f.fn.offset=function(a){var b=this[0];if(a)return this.each(function(b){f.offset.setOffset(this,a,b)});if(!b||!b.ownerDocument)return null;if(b===b.ownerDocument.body)return f.offset.bodyOffset(b);var c,d=b.offsetParent,e=b,g=b.ownerDocument,h=g.documentElement,i=g.body,j=g.defaultView,k=j?j.getComputedStyle(b,null):b.currentStyle,l=b.offsetTop,m=b.offsetLeft;while((b=b.parentNode)&&b!==i&&b!==h){if(f.support.fixedPosition&&k.position==="fixed")break;c=j?j.getComputedStyle(b,null):b.currentStyle,l-=b.scrollTop,m-=b.scrollLeft,b===d&&(l+=b.offsetTop,m+=b.offsetLeft,f.support.doesNotAddBorder&&(!f.support.doesAddBorderForTableAndCells||!cw.test(b.nodeName))&&(l+=parseFloat(c.borderTopWidth)||0,m+=parseFloat(c.borderLeftWidth)||0),e=d,d=b.offsetParent),f.support.subtractsBorderForOverflowNotVisible&&c.overflow!=="visible"&&(l+=parseFloat(c.borderTopWidth)||0,m+=parseFloat(c.borderLeftWidth)||0),k=c}if(k.position==="relative"||k.position==="static")l+=i.offsetTop,m+=i.offsetLeft;f.support.fixedPosition&&k.position==="fixed"&&(l+=Math.max(h.scrollTop,i.scrollTop),m+=Math.max(h.scrollLeft,i.scrollLeft));return{top:l,left:m}},f.offset={bodyOffset:function(a){var b=a.offsetTop,c=a.offsetLeft;f.support.doesNotIncludeMarginInBodyOffset&&(b+=parseFloat(f.css(a,"marginTop"))||0,c+=parseFloat(f.css(a,"marginLeft"))||0);return{top:b,left:c}},setOffset:function(a,b,c){var d=f.css(a,"position");d==="static"&&(a.style.position="relative");var e=f(a),g=e.offset(),h=f.css(a,"top"),i=f.css(a,"left"),j=(d==="absolute"||d==="fixed")&&f.inArray("auto",[h,i])>-1,k={},l={},m,n;j?(l=e.position(),m=l.top,n=l.left):(m=parseFloat(h)||0,n=parseFloat(i)||0),f.isFunction(b)&&(b=b.call(a,c,g)),b.top!=null&&(k.top=b.top-g.top+m),b.left!=null&&(k.left=b.left-g.left+n),"using"in b?b.using.call(a,k):e.css(k)}},f.fn.extend({position:function(){if(!this[0])return null;var a=this[0],b=this.offsetParent(),c=this.offset(),d=cx.test(b[0].nodeName)?{top:0,left:0}:b.offset();c.top-=parseFloat(f.css(a,"marginTop"))||0,c.left-=parseFloat(f.css(a,"marginLeft"))||0,d.top+=parseFloat(f.css(b[0],"borderTopWidth"))||0,d.left+=parseFloat(f.css(b[0],"borderLeftWidth"))||0;return{top:c.top-d.top,left:c.left-d.left}},offsetParent:function(){return this.map(function(){var a=this.offsetParent||c.body;while(a&&!cx.test(a.nodeName)&&f.css(a,"position")==="static")a=a.offsetParent;return a})}}),f.each(["Left","Top"],function(a,c){var d="scroll"+c;f.fn[d]=function(c){var e,g;if(c===b){e=this[0];if(!e)return null;g=cy(e);return g?"pageXOffset"in g?g[a?"pageYOffset":"pageXOffset"]:f.support.boxModel&&g.document.documentElement[d]||g.document.body[d]:e[d]}return this.each(function(){g=cy(this),g?g.scrollTo(a?f(g).scrollLeft():c,a?c:f(g).scrollTop()):this[d]=c})}}),f.each(["Height","Width"],function(a,c){var d=c.toLowerCase();f.fn["inner"+c]=function(){var a=this[0];return a?a.style?parseFloat(f.css(a,d,"padding")):this[d]():null},f.fn["outer"+c]=function(a){var b=this[0];return b?b.style?parseFloat(f.css(b,d,a?"margin":"border")):this[d]():null},f.fn[d]=function(a){var e=this[0];if(!e)return a==null?null:this;if(f.isFunction(a))return this.each(function(b){var c=f(this);c[d](a.call(this,b,c[d]()))});if(f.isWindow(e)){var g=e.document.documentElement["client"+c],h=e.document.body;return e.document.compatMode==="CSS1Compat"&&g||h&&h["client"+c]||g}if(e.nodeType===9)return Math.max(e.documentElement["client"+c],e.body["scroll"+c],e.documentElement["scroll"+c],e.body["offset"+c],e.documentElement["offset"+c]);if(a===b){var i=f.css(e,d),j=parseFloat(i);return f.isNumeric(j)?j:i}return this.css(d,typeof a=="string"?a:a+"px")}}),a.jQuery=a.$=f,typeof define=="function"&&define.amd&&define.amd.jQuery&&define("jquery",[],function(){return f})})(window);function createSourceLinks() {
    $('.method_details_list .source_code').
        before("<span class='showSource'>[<a href='#' class='toggleSource'>View source</a>]</span>");
    $('.toggleSource').toggle(function() {
       $(this).parent().nextAll('.source_code').slideDown(100);
       $(this).text("Hide source");
    },
    function() {
        $(this).parent().nextAll('.source_code').slideUp(100);
        $(this).text("View source");
    });
}

function createDefineLinks() {
    var tHeight = 0;
    $('.defines').after(" <a href='#' class='toggleDefines'>more...</a>");
    $('.toggleDefines').toggle(function() {
        tHeight = $(this).parent().prev().height();
        $(this).prev().show();
        $(this).parent().prev().height($(this).parent().height());
        $(this).text("(less)");
    },
    function() {
        $(this).prev().hide();
        $(this).parent().prev().height(tHeight);
        $(this).text("more...");
    });
}

function createFullTreeLinks() {
    var tHeight = 0;
    $('.inheritanceTree').toggle(function() {
        tHeight = $(this).parent().prev().height();
        $(this).parent().toggleClass('showAll');
        $(this).text("(hide)");
        $(this).parent().prev().height($(this).parent().height());
    },
    function() {
        $(this).parent().toggleClass('showAll');
        $(this).parent().prev().height(tHeight);
        $(this).text("show all");
    });
}

function fixBoxInfoHeights() {
    $('dl.box dd.r1, dl.box dd.r2').each(function() {
       $(this).prev().height($(this).height());
    });
}

function searchFrameLinks() {
  $('.full_list_link').click(function() {
    toggleSearchFrame(this, $(this).attr('href'));
    return false;
  });
}

function toggleSearchFrame(id, link) {
  var frame = $('#search_frame');
  $('#search a').removeClass('active').addClass('inactive');
  if (frame.attr('src') == link && frame.css('display') != "none") {
    frame.slideUp(100);
    $('#search a').removeClass('active inactive');
  }
  else {
    $(id).addClass('active').removeClass('inactive');
    frame.attr('src', link).slideDown(100);
  }
}

function linkSummaries() {
  $('.summary_signature').click(function() {
    document.location = $(this).find('a').attr('href');
  });
}

function framesInit() {
  if (hasFrames) {
    document.body.className = 'frames';
    $('#menu .noframes a').attr('href', document.location);
    try {
      window.top.document.title = $('html head title').text();
    } catch(error) {
      // some browsers will not allow this when serving from file://
      // but we don't want to stop the world.
    }
  }
  else {
    $('#menu .noframes a').text('frames').attr('href', framesUrl);
  }
}

function keyboardShortcuts() {
  if (window.top.frames.main) return;
  $(document).keypress(function(evt) {
    if (evt.altKey || evt.ctrlKey || evt.metaKey || evt.shiftKey) return;
    if (typeof evt.target !== "undefined" &&
        (evt.target.nodeName == "INPUT" ||
        evt.target.nodeName == "TEXTAREA")) return;
    switch (evt.charCode) {
      case 67: case 99:  $('#class_list_link').click(); break;  // 'c'
      case 77: case 109: $('#method_list_link').click(); break; // 'm'
      case 70: case 102: $('#file_list_link').click(); break;   // 'f'
      default: break;
    }
  });
}

function summaryToggle() {
  $('.summary_toggle').click(function() {
    if (localStorage) {
      localStorage.summaryCollapsed = $(this).text();
    }
    $('.summary_toggle').each(function() {
      $(this).text($(this).text() == "collapse" ? "expand" : "collapse");
      var next = $(this).parent().parent().nextAll('ul.summary').first();
      if (next.hasClass('compact')) {
        next.toggle();
        next.nextAll('ul.summary').first().toggle();
      }
      else if (next.hasClass('summary')) {
        var list = $('<ul class="summary compact" />');
        list.html(next.html());
        list.find('.summary_desc, .note').remove();
        list.find('a').each(function() {
          $(this).html($(this).find('strong').html());
          $(this).parent().html($(this)[0].outerHTML);
        });
        next.before(list);
        next.toggle();
      }
    });
    return false;
  });
  if (localStorage) {
    if (localStorage.summaryCollapsed == "collapse") {
      $('.summary_toggle').first().click();
    }
    else localStorage.summaryCollapsed = "expand";
  }
}

function fixOutsideWorldLinks() {
  $('a').each(function() {
    if (window.location.host != this.host) this.target = '_parent';
  });
}

function generateTOC() {
  if ($('#filecontents').length === 0) return;
  var _toc = $('<ol class="top"></ol>');
  var show = false;
  var toc = _toc;
  var counter = 0;
  var tags = ['h2', 'h3', 'h4', 'h5', 'h6'];
  var i;
  if ($('#filecontents h1').length > 1) tags.unshift('h1');
  for (i = 0; i < tags.length; i++) { tags[i] = '#filecontents ' + tags[i]; }
  var lastTag = parseInt(tags[0][1], 10);
  $(tags.join(', ')).each(function() {
    if ($(this).parents('.method_details .docstring').length != 0) return;
    if (this.id == "filecontents") return;
    show = true;
    var thisTag = parseInt(this.tagName[1], 10);
    if (this.id.length === 0) {
      var proposedId = $(this).attr('toc-id');
      if (typeof(proposedId) != "undefined") this.id = proposedId;
      else {
        var proposedId = $(this).text().replace(/[^a-z0-9-]/ig, '_');
        if ($('#' + proposedId).length > 0) { proposedId += counter; counter++; }
        this.id = proposedId;
      }
    }
    if (thisTag > lastTag) {
      for (i = 0; i < thisTag - lastTag; i++) {
        var tmp = $('<ol/>'); toc.append(tmp); toc = tmp;
      }
    }
    if (thisTag < lastTag) {
      for (i = 0; i < lastTag - thisTag; i++) toc = toc.parent();
    }
    var title = $(this).attr('toc-title');
    if (typeof(title) == "undefined") title = $(this).text();
    toc.append('<li><a href="#' + this.id + '">' + title + '</a></li>');
    lastTag = thisTag;
  });
  if (!show) return;
  html = '<div id="toc"><p class="title"><a class="hide_toc" href="#"><strong>Table of Contents</strong></a> <small>(<a href="#" class="float_toc">left</a>)</small></p></div>';
  $('#content').prepend(html);
  $('#toc').append(_toc);
  $('#toc .hide_toc').toggle(function() {
    $('#toc .top').slideUp('fast');
    $('#toc').toggleClass('hidden');
    $('#toc .title small').toggle();
  }, function() {
    $('#toc .top').slideDown('fast');
    $('#toc').toggleClass('hidden');
    $('#toc .title small').toggle();
  });
  $('#toc .float_toc').toggle(function() {
    $(this).text('float');
    $('#toc').toggleClass('nofloat');
  }, function() {
    $(this).text('left');
    $('#toc').toggleClass('nofloat');
  });
}

$(framesInit);
$(createSourceLinks);
$(createDefineLinks);
$(createFullTreeLinks);
$(fixBoxInfoHeights);
$(searchFrameLinks);
$(linkSummaries);
$(keyboardShortcuts);
$(summaryToggle);
$(fixOutsideWorldLinks);
$(generateTOC);

</script>

  </head>
  <body>
    <div id="content">
      <h1>Documentation by YARD 0.8.7.6</h1>
      <div id="readme">
  
</div><h1>Top Level Namespace
  
  
  
</h1>

<dl class="box">
  
  
    
  
    
      <dt class="r1">Includes:</dt>
      <dd class="r1"><span class='object_link'><a href="index.html" title="RosterPlayerData (module)">RosterPlayerData</a></span>, <span class='object_link'><a href="index.html" title="RosterPlayerValidations (module)">RosterPlayerValidations</a></span></dd>
      
    
  
  
  
</dl>
<div class="clear"></div>

<h2>Defined Under Namespace</h2>
<p class="children">
  
    
      <strong class="modules">Modules:</strong> <span class='object_link'><a href="index.html" title="RosterPlayerData (module)">RosterPlayerData</a></span>, <span class='object_link'><a href="index.html" title="RosterPlayerValidations (module)">RosterPlayerValidations</a></span>
    
  
    
      <strong class="classes">Classes:</strong> <span class='object_link'><a href="index.html" title="AddPlayerRowComponent (class)">AddPlayerRowComponent</a></span>, <span class='object_link'><a href="index.html" title="AddPlayersModal (class)">AddPlayersModal</a></span>, <span class='object_link'><a href="index.html" title="BaseComponent (class)">BaseComponent</a></span>, <span class='object_link'><a href="index.html" title="BaseHelper (class)">BaseHelper</a></span>, <span class='object_link'><a href="index.html" title="BaseModal (class)">BaseModal</a></span>, <span class='object_link'><a href="index.html" title="BasePage (class)">BasePage</a></span>, <span class='object_link'><a href="index.html" title="LoginHelper (class)">LoginHelper</a></span>, <span class='object_link'><a href="index.html" title="LoginPage (class)">LoginPage</a></span>, <span class='object_link'><a href="index.html" title="PlayerRowComponent (class)">PlayerRowComponent</a></span>, <span class='object_link'><a href="index.html" title="PlayerTableComponent (class)">PlayerTableComponent</a></span>, <span class='object_link'><a href="index.html" title="RemovePlayersModal (class)">RemovePlayersModal</a></span>, <span class='object_link'><a href="index.html" title="RosterPlayerHelper (class)">RosterPlayerHelper</a></span>, <span class='object_link'><a href="index.html" title="RosterPlayerPage (class)">RosterPlayerPage</a></span>
    
  
</p>








  
  
  
  
  
  
  <h2>Method Summary</h2>
  
  <h3 class="inherited">Methods included from <span class='object_link'><a href="index.html" title="RosterPlayerValidations (module)">RosterPlayerValidations</a></span></h3>
  <p class="inherited"><span class='object_link'><a href="index.html#validate_success_alert_present%3F-instance_method" title="RosterPlayerValidations#validate_success_alert_present? (method)">#validate_success_alert_present?</a></span>, <span class='object_link'><a href="index.html#validate_table_doesnt_have_player-instance_method" title="RosterPlayerValidations#validate_table_doesnt_have_player (method)">#validate_table_doesnt_have_player</a></span>, <span class='object_link'><a href="index.html#validate_table_has_player-instance_method" title="RosterPlayerValidations#validate_table_has_player (method)">#validate_table_has_player</a></span>, <span class='object_link'><a href="index.html#validate_table_size-instance_method" title="RosterPlayerValidations#validate_table_size (method)">#validate_table_size</a></span></p>

  
  
  
  
  
  
  
  
  <h3 class="inherited">Methods included from <span class='object_link'><a href="index.html" title="RosterPlayerData (module)">RosterPlayerData</a></span></h3>
  <p class="inherited"><span class='object_link'><a href="index.html#register_coaches-instance_method" title="RosterPlayerData#register_coaches (method)">#register_coaches</a></span>, <span class='object_link'><a href="index.html#register_orphan_invites-instance_method" title="RosterPlayerData#register_orphan_invites (method)">#register_orphan_invites</a></span>, <span class='object_link'><a href="index.html#register_pagination_players-instance_method" title="RosterPlayerData#register_pagination_players (method)">#register_pagination_players</a></span>, <span class='object_link'><a href="index.html#register_player-instance_method" title="RosterPlayerData#register_player (method)">#register_player</a></span>, <span class='object_link'><a href="index.html#register_players-instance_method" title="RosterPlayerData#register_players (method)">#register_players</a></span>, <span class='object_link'><a href="index.html#register_players_after_add-instance_method" title="RosterPlayerData#register_players_after_add (method)">#register_players_after_add</a></span>, <span class='object_link'><a href="index.html#register_positions-instance_method" title="RosterPlayerData#register_positions (method)">#register_positions</a></span>, <span class='object_link'><a href="index.html#register_team-instance_method" title="RosterPlayerData#register_team (method)">#register_team</a></span>, <span class='object_link'><a href="index.html#unregister_orphan_invites-instance_method" title="RosterPlayerData#unregister_orphan_invites (method)">#unregister_orphan_invites</a></span>, <span class='object_link'><a href="index.html#unregister_players-instance_method" title="RosterPlayerData#unregister_players (method)">#unregister_players</a></span>, <span class='object_link'><a href="index.html#unregister_players_after_add-instance_method" title="RosterPlayerData#unregister_players_after_add (method)">#unregister_players_after_add</a></span></p>



<h1>Module: RosterPlayerData
  
  
  
</h1>

<dl class="box">
  
  
    
  
    
  
  
  
    <dt class="r1 last">Defined in:</dt>
    <dd class="r1 last">resources/roster_player_basics_data.rb</dd>
  
</dl>
<div class="clear"></div>

<h2>Overview</h2><div class="docstring">
  <div class="discussion">
    
<p>Mock Data methods for Roster Player</p>


  </div>
</div>
<div class="tags">
  

</div>






  
    <h2>
      Instance Method Summary
      <small>(<a href="#" class="summary_toggle">collapse</a>)</small>
    </h2>

    <ul class="summary">
      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#register_coaches-instance_method" title="#register_coaches (instance method)">- (Object) <strong>register_coaches</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Registers
/players?direction=asc&amp;order_by=first_name%2Clast_name&amp;per_page=25&amp;season_id=226403&amp;team_id=1096538&amp;type=coach.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#register_orphan_invites-instance_method" title="#register_orphan_invites (instance method)">- (Object) <strong>register_orphan_invites</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Registers /roster_player_orphan_invites.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#register_pagination_players-instance_method" title="#register_pagination_players (instance method)">- (Object) <strong>register_pagination_players</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Registers
/players?direction=asc&amp;order_by=first_name%2Clast_name&amp;per_page=25&amp;season_id=226403&amp;team_id=1096538&amp;type=player
with more than 25 players.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#register_player-instance_method" title="#register_player (instance method)">- (Object) <strong>register_player</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Registers /players/9331888.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#register_players-instance_method" title="#register_players (instance method)">- (Object) <strong>register_players</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Registers
/players?direction=asc&amp;order_by=first_name%2Clast_name&amp;per_page=25&amp;season_id=226403&amp;team_id=1096538&amp;type=player&#39;.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#register_players_after_add-instance_method" title="#register_players_after_add (instance method)">- (Object) <strong>register_players_after_add</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Registers /players to use after adding a player.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#register_positions-instance_method" title="#register_positions (instance method)">- (Object) <strong>register_positions</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Registers /positions?sport_id=1.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#register_team-instance_method" title="#register_team (instance method)">- (Object) <strong>register_team</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Registers /teams/1096538.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#unregister_orphan_invites-instance_method" title="#unregister_orphan_invites (instance method)">- (Object) <strong>unregister_orphan_invites</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Unregisters /roster_player_orphan_invites.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#unregister_players-instance_method" title="#unregister_players (instance method)">- (Object) <strong>unregister_players</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Unregisters
/players?direction=asc&amp;order_by=first_name%2Clast_name&amp;per_page=25&amp;season_id=226403&amp;team_id=1096538&amp;type=player.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#unregister_players_after_add-instance_method" title="#unregister_players_after_add (instance method)">- (Object) <strong>unregister_players_after_add</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Unregisters /players.</p>
</div></span>
  
</li>

      
    </ul>
  



  <div id="instance_method_details" class="method_details_list">
    <h2>Instance Method Details</h2>

    
      <div class="method_details first">
  <h3 class="signature first" id="register_coaches-instance_method">
  
    - (<tt>Object</tt>) <strong>register_coaches</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Registers
/players?direction=asc&amp;order_by=first_name%2Clast_name&amp;per_page=25&amp;season_id=226403&amp;team_id=1096538&amp;type=coach</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


69
70
71
72
73
74
75
76
77</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'resources/roster_player_basics_data.rb', line 69</span>

<span class='kw'>def</span> <span class='id identifier rubyid_register_coaches'>register_coaches</span>
  <span class='id identifier rubyid_configurations'>configurations</span> <span class='op'>=</span> <span class='lbrace'>{</span><span class='rbrace'>}</span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>requestPath</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>/players?direction=asc&amp;order_by=first_name%2Clast_name&amp;per_page=25&amp;season_id=226403&amp;team_id=1096538&amp;type=coach</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>responseText</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>{&quot;result&quot;:[]}</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>eval</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>function (req,responseText) { return responseText; }</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>statusCode</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>200</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>delayTime</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>0</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_setMockRespond'>setMockRespond</span><span class='lparen'>(</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>localhost</span><span class='tstring_end'>&#39;</span></span><span class='comma'>,</span> <span class='const'>ENV</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>MSL_PORT</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span><span class='period'>.</span><span class='id identifier rubyid_to_i'>to_i</span><span class='comma'>,</span> <span class='id identifier rubyid_configurations'>configurations</span><span class='period'>.</span><span class='id identifier rubyid_to_json'>to_json</span><span class='rparen'>)</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="register_orphan_invites-instance_method">
  
    - (<tt>Object</tt>) <strong>register_orphan_invites</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Registers /roster_player_orphan_invites</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


37
38
39
40
41
42
43
44
45</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'resources/roster_player_basics_data.rb', line 37</span>

<span class='kw'>def</span> <span class='id identifier rubyid_register_orphan_invites'>register_orphan_invites</span>
  <span class='id identifier rubyid_configurations'>configurations</span> <span class='op'>=</span> <span class='lbrace'>{</span><span class='rbrace'>}</span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>requestPath</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>/roster_player_orphan_invites</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>responseText</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>{ &quot;result&quot;: { &quot;id&quot;: 615240, &quot;originator_type&quot;: &quot;RosterPlayer&quot;, &quot;originator_id&quot;: 9714582, &quot;email_address&quot;: { &quot;id&quot;: 3744229, &quot;address&quot;: &quot;selenium@sportngin.com&quot;, &quot;user_id&quot;: null, &quot;validated&quot;: null, &quot;is_primary&quot;: true } } }</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>eval</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>function (req,responseText) { return responseText; }</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>statusCode</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>201</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>delayTime</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>0</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_setMockRespond'>setMockRespond</span><span class='lparen'>(</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>localhost</span><span class='tstring_end'>&#39;</span></span><span class='comma'>,</span> <span class='const'>ENV</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>MSL_PORT</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span><span class='period'>.</span><span class='id identifier rubyid_to_i'>to_i</span><span class='comma'>,</span> <span class='id identifier rubyid_configurations'>configurations</span><span class='period'>.</span><span class='id identifier rubyid_to_json'>to_json</span><span class='rparen'>)</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="register_pagination_players-instance_method">
  
    - (<tt>Object</tt>) <strong>register_pagination_players</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Registers
/players?direction=asc&amp;order_by=first_name%2Clast_name&amp;per_page=25&amp;season_id=226403&amp;team_id=1096538&amp;type=player
with more than 25 players</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


102
103
104
105
106
107
108
109
110</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'resources/roster_player_basics_data.rb', line 102</span>

<span class='kw'>def</span> <span class='id identifier rubyid_register_pagination_players'>register_pagination_players</span>
  <span class='id identifier rubyid_configurations'>configurations</span> <span class='op'>=</span> <span class='lbrace'>{</span><span class='rbrace'>}</span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>requestPath</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>/players?direction=asc&amp;order_by=first_name%2Clast_name&amp;per_page=25&amp;season_id=226403&amp;team_id=1096538&amp;type=player</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>responseText</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>{ &quot;metadata&quot;: { &quot;current_user&quot;: { &quot;id&quot;: 2272067, &quot;user_name&quot;: &quot;selenium&quot;, &quot;uri&quot;: &quot;https://user.sportngin.com/users/2272067&quot;, &quot;first_name&quot;: &quot;Selenium&quot;, &quot;last_name&quot;: &quot;Automation&quot;, &quot;authentication&quot;: { &quot;access_token&quot;: &quot;14b65e156bda615cff97c7cea6fcbb5c&quot; } }, &quot;pagination&quot;: { &quot;total&quot;: 36, &quot;total_pages&quot;: 2, &quot;first_page&quot;: true, &quot;last_page&quot;: false, &quot;current_page&quot;: 1, &quot;limit&quot;: 25, &quot;offset&quot;: 0 } }, &quot;result&quot;: [ { &quot;id&quot;: 9331888, &quot;first_name&quot;: &quot;Astro&quot;, &quot;last_name&quot;: &quot;JetsonTest&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586508, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591803, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9331881, &quot;first_name&quot;: &quot;BamBam&quot;, &quot;last_name&quot;: &quot;Rubble&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586502, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591795, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9331884, &quot;first_name&quot;: &quot;Barney&quot;, &quot;last_name&quot;: &quot;Rubble&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586501, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591799, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9331626, &quot;first_name&quot;: &quot;Bart&quot;, &quot;last_name&quot;: &quot;Simpson&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586216, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591781, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9331883, &quot;first_name&quot;: &quot;Betty&quot;, &quot;last_name&quot;: &quot;Rubble&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586503, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591797, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9331887, &quot;first_name&quot;: &quot;Elroy&quot;, &quot;last_name&quot;: &quot;JetsonTest&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586507, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591802, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9287470, &quot;first_name&quot;: &quot;Fred&quot;, &quot;last_name&quot;: &quot;Flintstone&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15530778, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 589067, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9287469, &quot;first_name&quot;: &quot;George&quot;, &quot;last_name&quot;: &quot;JetsonTest&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15530777, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 589068, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9331627, &quot;first_name&quot;: &quot;Homer&quot;, &quot;last_name&quot;: &quot;Simpson&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586214, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591783, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9331885, &quot;first_name&quot;: &quot;Jane&quot;, &quot;last_name&quot;: &quot;JetsonTest&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586505, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591800, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9331886, &quot;first_name&quot;: &quot;Judy&quot;, &quot;last_name&quot;: &quot;JetsonTest&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586506, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591801, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9331629, &quot;first_name&quot;: &quot;Lisa&quot;, &quot;last_name&quot;: &quot;Simpson&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586218, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591786, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9331630, &quot;first_name&quot;: &quot;Maggie&quot;, &quot;last_name&quot;: &quot;Simpson&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586219, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591787, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9331625, &quot;first_name&quot;: &quot;Marge&quot;, &quot;last_name&quot;: &quot;Simpson&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586215, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591782, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9331880, &quot;first_name&quot;: &quot;Pebbles&quot;, &quot;last_name&quot;: &quot;Flintstone&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586499, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591796, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9331624, &quot;first_name&quot;: &quot;Scooby&quot;, &quot;last_name&quot;: &quot;Doo&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586212, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591785, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9331628, &quot;first_name&quot;: &quot;Scrappy&quot;, &quot;last_name&quot;: &quot;Doo&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586213, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591784, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 9331882, &quot;first_name&quot;: &quot;Wilma&quot;, &quot;last_name&quot;: &quot;Flintstone&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 15586500, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591798, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93318882, &quot;first_name&quot;: &quot;Astro&quot;, &quot;last_name&quot;: &quot;JetsonTest2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155865082, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5918032, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93318812, &quot;first_name&quot;: &quot;BamBam&quot;, &quot;last_name&quot;: &quot;Rubble2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155865022, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5917952, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93318842, &quot;first_name&quot;: &quot;Barney&quot;, &quot;last_name&quot;: &quot;Rubble2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155865012, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5917992, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93316262, &quot;first_name&quot;: &quot;Bart&quot;, &quot;last_name&quot;: &quot;Simpson2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155862162, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5917812, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93318832, &quot;first_name&quot;: &quot;Betty&quot;, &quot;last_name&quot;: &quot;Rubble2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155865032, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5917972, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93318872, &quot;first_name&quot;: &quot;Elroy&quot;, &quot;last_name&quot;: &quot;JetsonTest2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155865072, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5918022, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 92874702, &quot;first_name&quot;: &quot;Fred&quot;, &quot;last_name&quot;: &quot;Flintstone2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155307782, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5890672, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 92874692, &quot;first_name&quot;: &quot;George&quot;, &quot;last_name&quot;: &quot;JetsonTest2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155307772, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5890682, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93316272, &quot;first_name&quot;: &quot;Homer&quot;, &quot;last_name&quot;: &quot;Simpson2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155862142, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5917832, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93318852, &quot;first_name&quot;: &quot;Jane&quot;, &quot;last_name&quot;: &quot;JetsonTest2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155865052, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5918002, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93318862, &quot;first_name&quot;: &quot;Judy&quot;, &quot;last_name&quot;: &quot;JetsonTest2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155865062, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5918012, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93316292, &quot;first_name&quot;: &quot;Lisa&quot;, &quot;last_name&quot;: &quot;Simpson2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155862182, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5917862, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93316302, &quot;first_name&quot;: &quot;Maggie&quot;, &quot;last_name&quot;: &quot;Simpson2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155862192, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5917872, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93316252, &quot;first_name&quot;: &quot;Marge&quot;, &quot;last_name&quot;: &quot;Simpson2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155862152, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5917822, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93318802, &quot;first_name&quot;: &quot;Pebbles&quot;, &quot;last_name&quot;: &quot;Flintst2one&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155864992, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5917962, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93316242, &quot;first_name&quot;: &quot;Scooby&quot;, &quot;last_name&quot;: &quot;Doo2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155862122, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5917852, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93316282, &quot;first_name&quot;: &quot;Scrappy2&quot;, &quot;last_name&quot;: &quot;Doo&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155862132, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5917842, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 }, { &quot;id&quot;: 93318822, &quot;first_name&quot;: &quot;Wilma&quot;, &quot;last_name&quot;: &quot;Flintstone2&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 155865002, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 5917982, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 } ] }</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>eval</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>function (req,responseText) { return responseText; }</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>statusCode</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>200</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>delayTime</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>0</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_setMockRespond'>setMockRespond</span><span class='lparen'>(</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>localhost</span><span class='tstring_end'>&#39;</span></span><span class='comma'>,</span> <span class='const'>ENV</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>MSL_PORT</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span><span class='period'>.</span><span class='id identifier rubyid_to_i'>to_i</span><span class='comma'>,</span> <span class='id identifier rubyid_configurations'>configurations</span><span class='period'>.</span><span class='id identifier rubyid_to_json'>to_json</span><span class='rparen'>)</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="register_player-instance_method">
  
    - (<tt>Object</tt>) <strong>register_player</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Registers /players/9331888</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


91
92
93
94
95
96
97
98
99</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'resources/roster_player_basics_data.rb', line 91</span>

<span class='kw'>def</span> <span class='id identifier rubyid_register_player'>register_player</span>
  <span class='id identifier rubyid_configurations'>configurations</span> <span class='op'>=</span> <span class='lbrace'>{</span><span class='rbrace'>}</span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>requestPath</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>/players/9331888</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>responseText</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>{&quot;result&quot;: { &quot;id&quot;: 9331888, &quot;first_name&quot;: &quot;Astro&quot;, &quot;last_name&quot;: &quot;JetsonTest&quot;, &quot;jersey_number&quot;: &quot;5&quot;, &quot;persona_id&quot;: 15586508, &quot;positions&quot;: [ &quot;F&quot; ], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: { &quot;Date of Birth&quot;: &quot;11/13/1998&quot;, &quot;Gender&quot;: &quot;Male&quot; }, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;pending&quot;, &quot;invite_id&quot;: 591803, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 } }</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>eval</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>function (req,responseText) { return responseText; }</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>statusCode</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>200</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>delayTime</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>0</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_setMockRespond'>setMockRespond</span><span class='lparen'>(</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>localhost</span><span class='tstring_end'>&#39;</span></span><span class='comma'>,</span> <span class='const'>ENV</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>MSL_PORT</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span><span class='period'>.</span><span class='id identifier rubyid_to_i'>to_i</span><span class='comma'>,</span> <span class='id identifier rubyid_configurations'>configurations</span><span class='period'>.</span><span class='id identifier rubyid_to_json'>to_json</span><span class='rparen'>)</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="register_players-instance_method">
  
    - (<tt>Object</tt>) <strong>register_players</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Registers
/players?direction=asc&amp;order_by=first_name%2Clast_name&amp;per_page=25&amp;season_id=226403&amp;team_id=1096538&amp;type=player&#39;</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


21
22
23
24
25
26
27
28
29</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'resources/roster_player_basics_data.rb', line 21</span>

<span class='kw'>def</span> <span class='id identifier rubyid_register_players'>register_players</span>
  <span class='id identifier rubyid_configurations'>configurations</span> <span class='op'>=</span> <span class='lbrace'>{</span><span class='rbrace'>}</span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>requestPath</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>/players?direction=asc&amp;order_by=first_name%2Clast_name&amp;per_page=25&amp;season_id=226403&amp;team_id=1096538&amp;type=player</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>responseText</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>{&quot;result&quot;:[{&quot;id&quot;:9331888,&quot;first_name&quot;:&quot;Astro&quot;,&quot;last_name&quot;:&quot;JetsonTest&quot;,&quot;jersey_number&quot;:null,&quot;persona_id&quot;:15586508,&quot;positions&quot;:[],&quot;status&quot;:&quot;active&quot;,&quot;effective_status&quot;:&quot;active&quot;,&quot;type&quot;:&quot;player&quot;,&quot;thumbnails&quot;:{},&quot;thumbnails_ssl&quot;:{},&quot;org_id&quot;:11311,&quot;metadata_attrs&quot;:{},&quot;roster_id&quot;:1457166,&quot;season_id&quot;:226403,&quot;invite_status&quot;:&quot;pending&quot;,&quot;invite_id&quot;:591803,&quot;title&quot;:null,&quot;team_id&quot;:1096538}, {&quot;id&quot;:9331882,&quot;first_name&quot;:&quot;Wilma&quot;,&quot;last_name&quot;:&quot;Flintstone&quot;,&quot;jersey_number&quot;:null,&quot;persona_id&quot;:15586500,&quot;positions&quot;:[],&quot;status&quot;:&quot;active&quot;,&quot;effective_status&quot;:&quot;active&quot;,&quot;type&quot;:&quot;player&quot;,&quot;thumbnails&quot;:{},&quot;thumbnails_ssl&quot;:{},&quot;org_id&quot;:11311,&quot;metadata_attrs&quot;:{},&quot;roster_id&quot;:1457166,&quot;season_id&quot;:226403,&quot;invite_status&quot;:&quot;pending&quot;,&quot;invite_id&quot;:591798,&quot;title&quot;:null,&quot;team_id&quot;:1096538}]}</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>eval</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>function (req,responseText) { return responseText; }</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>statusCode</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>200</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>delayTime</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>0</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_setMockRespond'>setMockRespond</span><span class='lparen'>(</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>localhost</span><span class='tstring_end'>&#39;</span></span><span class='comma'>,</span> <span class='const'>ENV</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>MSL_PORT</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span><span class='period'>.</span><span class='id identifier rubyid_to_i'>to_i</span><span class='comma'>,</span> <span class='id identifier rubyid_configurations'>configurations</span><span class='period'>.</span><span class='id identifier rubyid_to_json'>to_json</span><span class='rparen'>)</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="register_players_after_add-instance_method">
  
    - (<tt>Object</tt>) <strong>register_players_after_add</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Registers /players to use after adding a player</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


48
49
50
51
52
53
54
55
56</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'resources/roster_player_basics_data.rb', line 48</span>

<span class='kw'>def</span> <span class='id identifier rubyid_register_players_after_add'>register_players_after_add</span>
  <span class='id identifier rubyid_configurations'>configurations</span> <span class='op'>=</span> <span class='lbrace'>{</span><span class='rbrace'>}</span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>requestPath</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>/players</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>responseText</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>{ &quot;result&quot;: { &quot;id&quot;: 9714582, &quot;first_name&quot;: &quot;Added&quot;, &quot;last_name&quot;: &quot;Player&quot;, &quot;jersey_number&quot;: null, &quot;persona_id&quot;: 16088711, &quot;positions&quot;: [], &quot;status&quot;: &quot;active&quot;, &quot;effective_status&quot;: &quot;active&quot;, &quot;type&quot;: &quot;player&quot;, &quot;thumbnails&quot;: {}, &quot;thumbnails_ssl&quot;: {}, &quot;org_id&quot;: 11311, &quot;metadata_attrs&quot;: {}, &quot;roster_id&quot;: 1457166, &quot;season_id&quot;: 226403, &quot;invite_status&quot;: &quot;uninvited&quot;, &quot;invite_id&quot;: null, &quot;title&quot;: null, &quot;team_id&quot;: 1096538 } }</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>eval</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>function (req,responseText) { return responseText; }</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>statusCode</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>201</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>delayTime</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>0</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_setMockRespond'>setMockRespond</span><span class='lparen'>(</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>localhost</span><span class='tstring_end'>&#39;</span></span><span class='comma'>,</span> <span class='const'>ENV</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>MSL_PORT</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span><span class='period'>.</span><span class='id identifier rubyid_to_i'>to_i</span><span class='comma'>,</span> <span class='id identifier rubyid_configurations'>configurations</span><span class='period'>.</span><span class='id identifier rubyid_to_json'>to_json</span><span class='rparen'>)</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="register_positions-instance_method">
  
    - (<tt>Object</tt>) <strong>register_positions</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Registers /positions?sport_id=1</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


80
81
82
83
84
85
86
87
88</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'resources/roster_player_basics_data.rb', line 80</span>

<span class='kw'>def</span> <span class='id identifier rubyid_register_positions'>register_positions</span>
  <span class='id identifier rubyid_configurations'>configurations</span> <span class='op'>=</span> <span class='lbrace'>{</span><span class='rbrace'>}</span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>requestPath</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>/positions?sport_id=1</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>responseText</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>{&quot;result&quot;:[{&quot;id&quot;:1,&quot;name&quot;:&quot;Forward&quot;,&quot;abbrev&quot;:&quot;F&quot;,&quot;sport_id&quot;:1,&quot;position&quot;:1},{&quot;id&quot;:2,&quot;name&quot;:&quot;Defense&quot;,&quot;abbrev&quot;:&quot;D&quot;,&quot;sport_id&quot;:1,&quot;position&quot;:2},{&quot;id&quot;:3,&quot;name&quot;:&quot;Goalie&quot;,&quot;abbrev&quot;:&quot;G&quot;,&quot;sport_id&quot;:1,&quot;position&quot;:3}]}</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>eval</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>function (req,responseText) { return responseText; }</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>statusCode</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>200</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>delayTime</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>0</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_setMockRespond'>setMockRespond</span><span class='lparen'>(</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>localhost</span><span class='tstring_end'>&#39;</span></span><span class='comma'>,</span> <span class='const'>ENV</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>MSL_PORT</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span><span class='period'>.</span><span class='id identifier rubyid_to_i'>to_i</span><span class='comma'>,</span> <span class='id identifier rubyid_configurations'>configurations</span><span class='period'>.</span><span class='id identifier rubyid_to_json'>to_json</span><span class='rparen'>)</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="register_team-instance_method">
  
    - (<tt>Object</tt>) <strong>register_team</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Registers /teams/1096538</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


10
11
12
13
14
15
16
17
18</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'resources/roster_player_basics_data.rb', line 10</span>

<span class='kw'>def</span> <span class='id identifier rubyid_register_team'>register_team</span>
  <span class='id identifier rubyid_configurations'>configurations</span> <span class='op'>=</span> <span class='lbrace'>{</span><span class='rbrace'>}</span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>requestPath</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>/teams/1096538</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>responseText</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>{&quot;result&quot;:{&quot;id&quot;:1096538,&quot;name&quot;:&quot;Team Management&quot;,&quot;sport_id&quot;:1,&quot;org_id&quot;:[11311],&quot;short_name&quot;:&quot;TeamMgmt&quot;,&quot;abbrev&quot;:&quot;TM&quot;,&quot;primary_color&quot;:&quot;222222&quot;,&quot;secondary_color&quot;:&quot;666666&quot;,&quot;gender&quot;:null,&quot;home_club&quot;:null,&quot;home_city&quot;:null,&quot;home_state&quot;:null,&quot;home_country&quot;:null,&quot;platform_team_id&quot;:null,&quot;sport_name&quot;:&quot;Ice Hockey&quot;,&quot;timezone&quot;:&quot;US/Central&quot;,&quot;sport_stat_enabled&quot;:true,&quot;crest&quot;:{&quot;primary_color&quot;:&quot;222222&quot;,&quot;secondary_color&quot;:&quot;666666&quot;},&quot;permissions&quot;:{&quot;read&quot;:true,&quot;write&quot;:true},&quot;metadata_attrs&quot;:{},&quot;seasons&quot;:[{&quot;permissions&quot;:{&quot;read&quot;:true,&quot;write&quot;:true},&quot;id&quot;:226403,&quot;name&quot;:&quot;2016&quot;,&quot;league&quot;:{&quot;league_id&quot;:null,&quot;solo_team_league_id&quot;:135646,&quot;name&quot;:&quot;Solo&quot;},&quot;current&quot;:true,&quot;subseasons&quot;:[{&quot;id&quot;:247304,&quot;name&quot;:&quot;Regular Season&quot;,&quot;current&quot;:true}]}],&quot;coach_variables&quot;:[{&quot;name&quot;:&quot;Date of Birth&quot;,&quot;description&quot;:null},{&quot;name&quot;:&quot;Gender&quot;,&quot;description&quot;:null}],&quot;player_variables&quot;:[{&quot;name&quot;:&quot;Date of Birth&quot;,&quot;description&quot;:null},{&quot;name&quot;:&quot;Gender&quot;,&quot;description&quot;:null}],&quot;team_variables&quot;:[]}}</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>eval</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>function (req,responseText) { return responseText; }</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>statusCode</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>200</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_configurations'>configurations</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>delayTime</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span> <span class='op'>=</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>0</span><span class='tstring_end'>&#39;</span></span>
  <span class='id identifier rubyid_setMockRespond'>setMockRespond</span><span class='lparen'>(</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>localhost</span><span class='tstring_end'>&#39;</span></span><span class='comma'>,</span> <span class='const'>ENV</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>MSL_PORT</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span><span class='period'>.</span><span class='id identifier rubyid_to_i'>to_i</span><span class='comma'>,</span> <span class='id identifier rubyid_configurations'>configurations</span><span class='period'>.</span><span class='id identifier rubyid_to_json'>to_json</span><span class='rparen'>)</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="unregister_orphan_invites-instance_method">
  
    - (<tt>Object</tt>) <strong>unregister_orphan_invites</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Unregisters /roster_player_orphan_invites</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


59
60
61</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'resources/roster_player_basics_data.rb', line 59</span>

<span class='kw'>def</span> <span class='id identifier rubyid_unregister_orphan_invites'>unregister_orphan_invites</span>
  <span class='id identifier rubyid_unRegisterMock'>unRegisterMock</span><span class='lparen'>(</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>localhost</span><span class='tstring_end'>&#39;</span></span><span class='comma'>,</span> <span class='const'>ENV</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>MSL_PORT</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span><span class='period'>.</span><span class='id identifier rubyid_to_i'>to_i</span><span class='comma'>,</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>/roster_player_orphan_invites</span><span class='tstring_end'>&#39;</span></span><span class='rparen'>)</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="unregister_players-instance_method">
  
    - (<tt>Object</tt>) <strong>unregister_players</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Unregisters
/players?direction=asc&amp;order_by=first_name%2Clast_name&amp;per_page=25&amp;season_id=226403&amp;team_id=1096538&amp;type=player</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


32
33
34</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'resources/roster_player_basics_data.rb', line 32</span>

<span class='kw'>def</span> <span class='id identifier rubyid_unregister_players'>unregister_players</span>
  <span class='id identifier rubyid_unRegisterMock'>unRegisterMock</span><span class='lparen'>(</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>localhost</span><span class='tstring_end'>&#39;</span></span><span class='comma'>,</span> <span class='const'>ENV</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>MSL_PORT</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span><span class='period'>.</span><span class='id identifier rubyid_to_i'>to_i</span><span class='comma'>,</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>/players?direction=asc&amp;order_by=first_name%2Clast_name&amp;per_page=25&amp;season_id=226403&amp;team_id=1096538&amp;type=player</span><span class='tstring_end'>&#39;</span></span><span class='rparen'>)</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="unregister_players_after_add-instance_method">
  
    - (<tt>Object</tt>) <strong>unregister_players_after_add</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Unregisters /players</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


64
65
66</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'resources/roster_player_basics_data.rb', line 64</span>

<span class='kw'>def</span> <span class='id identifier rubyid_unregister_players_after_add'>unregister_players_after_add</span>
  <span class='id identifier rubyid_unRegisterMock'>unRegisterMock</span><span class='lparen'>(</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>localhost</span><span class='tstring_end'>&#39;</span></span><span class='comma'>,</span> <span class='const'>ENV</span><span class='lbracket'>[</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>MSL_PORT</span><span class='tstring_end'>&#39;</span></span><span class='rbracket'>]</span><span class='period'>.</span><span class='id identifier rubyid_to_i'>to_i</span><span class='comma'>,</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>/players</span><span class='tstring_end'>&#39;</span></span><span class='rparen'>)</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
  </div>


<h1>Module: RosterPlayerValidations
  
  
  
</h1>

<dl class="box">
  
  
    
  
    
  
  
  
    <dt class="r1 last">Defined in:</dt>
    <dd class="r1 last">validations/roster_player_basics_validation.rb</dd>
  
</dl>
<div class="clear"></div>

<h2>Overview</h2><div class="docstring">
  <div class="discussion">
    
<p>Validations for the Roster Player page</p>


  </div>
</div>
<div class="tags">
  

</div>






  
    <h2>
      Instance Method Summary
      <small>(<a href="#" class="summary_toggle">collapse</a>)</small>
    </h2>

    <ul class="summary">
      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#validate_success_alert_present%3F-instance_method" title="#validate_success_alert_present? (instance method)">- (Boolean) <strong>validate_success_alert_present?</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Validates the success alert appears.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#validate_table_doesnt_have_player-instance_method" title="#validate_table_doesnt_have_player (instance method)">- (Object) <strong>validate_table_doesnt_have_player</strong>(player) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Validates the table doesn&#39;t have a player.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#validate_table_has_player-instance_method" title="#validate_table_has_player (instance method)">- (Object) <strong>validate_table_has_player</strong>(player) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Validates the table has a player.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#validate_table_size-instance_method" title="#validate_table_size (instance method)">- (Object) <strong>validate_table_size</strong>(expected_size) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Validates the table size.</p>
</div></span>
  
</li>

      
    </ul>
  



  <div id="instance_method_details" class="method_details_list">
    <h2>Instance Method Details</h2>

    
      <div class="method_details first">
  <h3 class="signature first" id="validate_success_alert_present?-instance_method">
  
    - (<tt>Boolean</tt>) <strong>validate_success_alert_present?</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Validates the success alert appears</p>


  </div>
</div>
<div class="tags">
  
<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>Boolean</tt>)</span>
      
      
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


11
12
13
14</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'validations/roster_player_basics_validation.rb', line 11</span>

<span class='kw'>def</span> <span class='id identifier rubyid_validate_success_alert_present?'>validate_success_alert_present?</span>
  <span class='id identifier rubyid_page'>page</span> <span class='op'>=</span> <span class='const'>RosterPlayerPage</span><span class='period'>.</span><span class='id identifier rubyid_new'>new</span> <span class='gvar'>$browser</span>
  <span class='id identifier rubyid_expect'>expect</span><span class='lparen'>(</span><span class='id identifier rubyid_page'>page</span><span class='period'>.</span><span class='id identifier rubyid_success_alert'>success_alert</span><span class='period'>.</span><span class='id identifier rubyid_present?'>present?</span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_to'>to</span> <span class='id identifier rubyid_be_truthy'>be_truthy</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="validate_table_doesnt_have_player-instance_method">
  
    - (<tt>Object</tt>) <strong>validate_table_doesnt_have_player</strong>(player) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Validates the table doesn&#39;t have a player</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>player</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


25
26
27
28</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'validations/roster_player_basics_validation.rb', line 25</span>

<span class='kw'>def</span> <span class='id identifier rubyid_validate_table_doesnt_have_player'>validate_table_doesnt_have_player</span><span class='lparen'>(</span><span class='id identifier rubyid_player'>player</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_page'>page</span> <span class='op'>=</span> <span class='const'>RosterPlayerPage</span><span class='period'>.</span><span class='id identifier rubyid_new'>new</span> <span class='gvar'>$browser</span>
  <span class='id identifier rubyid_expect'>expect</span><span class='lparen'>(</span><span class='id identifier rubyid_page'>page</span><span class='period'>.</span><span class='id identifier rubyid_players_table'>players_table</span><span class='period'>.</span><span class='id identifier rubyid_has_player?'>has_player?</span> <span class='id identifier rubyid_player'>player</span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_to'>to</span> <span class='id identifier rubyid_be_falsey'>be_falsey</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="validate_table_has_player-instance_method">
  
    - (<tt>Object</tt>) <strong>validate_table_has_player</strong>(player) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Validates the table has a player</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>player</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


18
19
20
21</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'validations/roster_player_basics_validation.rb', line 18</span>

<span class='kw'>def</span> <span class='id identifier rubyid_validate_table_has_player'>validate_table_has_player</span><span class='lparen'>(</span><span class='id identifier rubyid_player'>player</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_page'>page</span> <span class='op'>=</span> <span class='const'>RosterPlayerPage</span><span class='period'>.</span><span class='id identifier rubyid_new'>new</span> <span class='gvar'>$browser</span>
  <span class='id identifier rubyid_expect'>expect</span><span class='lparen'>(</span><span class='id identifier rubyid_page'>page</span><span class='period'>.</span><span class='id identifier rubyid_players_table'>players_table</span><span class='period'>.</span><span class='id identifier rubyid_has_player?'>has_player?</span> <span class='id identifier rubyid_player'>player</span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_to'>to</span> <span class='id identifier rubyid_be_truthy'>be_truthy</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="validate_table_size-instance_method">
  
    - (<tt>Object</tt>) <strong>validate_table_size</strong>(expected_size) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Validates the table size</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>expected_size</span>
      
      
        <span class='type'>(<tt>Fixnum</tt>)</span>
      
      
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


5
6
7
8</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'validations/roster_player_basics_validation.rb', line 5</span>

<span class='kw'>def</span> <span class='id identifier rubyid_validate_table_size'>validate_table_size</span><span class='lparen'>(</span><span class='id identifier rubyid_expected_size'>expected_size</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_page'>page</span> <span class='op'>=</span> <span class='const'>RosterPlayerPage</span><span class='period'>.</span><span class='id identifier rubyid_new'>new</span> <span class='gvar'>$browser</span>
  <span class='id identifier rubyid_expect'>expect</span><span class='lparen'>(</span><span class='id identifier rubyid_page'>page</span><span class='period'>.</span><span class='id identifier rubyid_players_table'>players_table</span><span class='period'>.</span><span class='id identifier rubyid_size'>size</span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_to'>to</span> <span class='id identifier rubyid_eq'>eq</span> <span class='id identifier rubyid_expected_size'>expected_size</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
  </div>


<h1>Class: BasePage
  
  
  
</h1>

<dl class="box">
  
    <dt class="r1">Inherits:</dt>
    <dd class="r1">
      <span class="inheritName">Object</span>
      
        <ul class="fullTree">
          <li>Object</li>
          
            <li class="next">BasePage</li>
          
        </ul>
        <a href="#" class="inheritanceTree">show all</a>
      
      </dd>
    
  
  
    
  
    
  
  
  
    <dt class="r2 last">Defined in:</dt>
    <dd class="r2 last">pages/base_page.rb</dd>
  
</dl>
<div class="clear"></div>

<h2>Overview</h2><div class="docstring">
  <div class="discussion">
    
<p>The base page for all SportNgin pages (excluding Tournament)</p>


  </div>
</div>
<div class="tags">
  

</div><div id="subclasses">
  <h2>Direct Known Subclasses</h2>
  <p class="children"><span class='object_link'><a href="" title="LoginPage (class)">LoginPage</a></span>, <span class='object_link'><a href="" title="RosterPlayerPage (class)">RosterPlayerPage</a></span></p>
</div>







  
    <h2>
      Class Method Summary
      <small>(<a href="#" class="summary_toggle">collapse</a>)</small>
    </h2>

    <ul class="summary">
      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#area-class_method" title="area (class method)">+ (Object) <strong>area</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each area() defined in the page object these methods are added: *  -
Returns the area.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#areas-class_method" title="areas (class method)">+ (Object) <strong>areas</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each areas() defined in the page object these methods are added: *  -
Returns an array of matching areas.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#button-class_method" title="button (class method)">+ (Object) <strong>button</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each button() defined in the page object these methods are added: *  -
Returns the button.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#buttons-class_method" title="buttons (class method)">+ (Object) <strong>buttons</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each buttons() defined in the page object these methods are added: *  -
Returns an array of matching buttons.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#checkbox-class_method" title="checkbox (class method)">+ (Object) <strong>checkbox</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each checkbox() defined in the page object these methods are added: * 
- Returns the checkbox.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#checkboxes-class_method" title="checkboxes (class method)">+ (Object) <strong>checkboxes</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each checkboxes() defined in the page object these methods are added: *
- Returns an array of matching checkboxes.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#div-class_method" title="div (class method)">+ (Object) <strong>div</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each div() defined in the page object these methods are added: *  -
Returns the first matching div.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#divs-class_method" title="divs (class method)">+ (Object) <strong>divs</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each divs() defined in the page object these methods are added: *  -
Returns an array of matching divs.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#dlist-class_method" title="dlist (class method)">+ (Object) <strong>dlist</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each dlist() defined in the page object these methods are added: *  -
Returns the dlist.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#dlists-class_method" title="dlists (class method)">+ (Object) <strong>dlists</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each dlists() defined in the page object these methods are added: *  -
Returns an array of matching dlists.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#dropdown-class_method" title="dropdown (class method)">+ (Object) <strong>dropdown</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each dropdown() defined in the page object these methods are added: * 
- Returns the first matching dropdown.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#dropdowns-class_method" title="dropdowns (class method)">+ (Object) <strong>dropdowns</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each dropdowns() defined in the page object these methods are added: * 
- Returns an array of matching dropdowns.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#element-class_method" title="element (class method)">+ (Object) <strong>element</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each element() defined in the page object these methods are added: *  -
Returns the element.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#elements-class_method" title="elements (class method)">+ (Object) <strong>elements</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each elements() defined in the page object these methods are added: * 
- Returns an array of matching elements.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#expected_element-class_method" title="expected_element (class method)">+ (Object) <strong>expected_element</strong>(type, identifier, timeout = Watir.default_timeout) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Creates the expected_element? method to each page object.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#file_field-class_method" title="file_field (class method)">+ (Object) <strong>file_field</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each file_field() defined in the page object these methods are added: *
- Returns the file_field.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#file_fields-class_method" title="file_fields (class method)">+ (Object) <strong>file_fields</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each file_fields() defined in the page object these methods are added:
*  - Returns an array of matching file_fields.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#font-class_method" title="font (class method)">+ (Object) <strong>font</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each font() defined in the page object these methods are added: *  -
Returns the font.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#fonts-class_method" title="fonts (class method)">+ (Object) <strong>fonts</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each fonts() defined in the page object these methods are added: *  -
Returns an array of matching fonts.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#form-class_method" title="form (class method)">+ (Object) <strong>form</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each form() defined in the page object these methods are added: *  -
Returns the form.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#forms-class_method" title="forms (class method)">+ (Object) <strong>forms</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each forms() defined in the page object these methods are added: *  -
Returns an array of matching forms.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#h1-class_method" title="h1 (class method)">+ (Object) <strong>h1</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each h1() defined in the page object these methods are added: *  -
Returns the first matching h1.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#h1s-class_method" title="h1s (class method)">+ (Object) <strong>h1s</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each h1s() defined in the page object these methods are added: *  -
Returns an array of matching h1s.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#h2-class_method" title="h2 (class method)">+ (Object) <strong>h2</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each h1() defined in the page object these methods are added: *  -
Returns the first matching h2.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#h2s-class_method" title="h2s (class method)">+ (Object) <strong>h2s</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each h2s() defined in the page object these methods are added: *  -
Returns an array of matching h2s.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#h3-class_method" title="h3 (class method)">+ (Object) <strong>h3</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each h3() defined in the page object these methods are added: *  -
Returns the first matching h3.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#h3s-class_method" title="h3s (class method)">+ (Object) <strong>h3s</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each h3s() defined in the page object these methods are added: *  -
Returns an array of matching h3s.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#h4-class_method" title="h4 (class method)">+ (Object) <strong>h4</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each h4() defined in the page object these methods are added: *  -
Returns the first matching h4.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#h4s-class_method" title="h4s (class method)">+ (Object) <strong>h4s</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each h4s() defined in the page object these methods are added: *  -
Returns an array of matching h4s.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#h5-class_method" title="h5 (class method)">+ (Object) <strong>h5</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each h5() defined in the page object these methods are added: *  -
Returns the first matching h5.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#h5s-class_method" title="h5s (class method)">+ (Object) <strong>h5s</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each h5s() defined in the page object these methods are added: *  -
Returns an array of matching h5s.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#h7-class_method" title="h7 (class method)">+ (Object) <strong>h7</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each h7() defined in the page object these methods are added: *  -
Returns the first matching h7.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#h7s-class_method" title="h7s (class method)">+ (Object) <strong>h7s</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each h7s() defined in the page object these methods are added: *  -
Returns an array of matching h7s.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#hidden-class_method" title="hidden (class method)">+ (Object) <strong>hidden</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each hidden() defined in the page object these methods are added: *  -
Returns the hidden.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#hiddens-class_method" title="hiddens (class method)">+ (Object) <strong>hiddens</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each hiddens() defined in the page object these methods are added: *  -
Returns an array of matching hiddens.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#iframe-class_method" title="iframe (class method)">+ (Object) <strong>iframe</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each iframe() defined in the page object these methods are added: *  -
Returns the iframe.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#iframes-class_method" title="iframes (class method)">+ (Object) <strong>iframes</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each iframes() defined in the page object these methods are added: *  -
Returns an array of matching iframes.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#image-class_method" title="image (class method)">+ (Object) <strong>image</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each image() defined in the page object these methods are added: *  -
Returns the image.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#images-class_method" title="images (class method)">+ (Object) <strong>images</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each images() defined in the page object these methods are added: *  -
Returns an array of matching images.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#input-class_method" title="input (class method)">+ (Object) <strong>input</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each input() defined in the page object these methods are added: *  -
Returns the input.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#inputs-class_method" title="inputs (class method)">+ (Object) <strong>inputs</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each inputs() defined in the page object these methods are added: *  -
Returns an array of matching inputs.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#li-class_method" title="li (class method)">+ (Object) <strong>li</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each li() defined in the page object these methods are added: *  -
Returns the first matching li.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#link-class_method" title="link (class method)">+ (Object) <strong>link</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each link() defined in the page object these methods are added: *  -
Returns the link.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#links-class_method" title="links (class method)">+ (Object) <strong>links</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each links() defined in the page object these methods are added: *  -
Returns an array of matching links.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#lis-class_method" title="lis (class method)">+ (Object) <strong>lis</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each lis() defined in the page object these methods are added: *  -
Returns an array of matching lis.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#option-class_method" title="option (class method)">+ (Object) <strong>option</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each option() defined in the page object these methods are added: *  -
Returns the option.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#options-class_method" title="options (class method)">+ (Object) <strong>options</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each options() defined in the page object these methods are added: *  -
Returns an array of matching options.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#page_url-class_method" title="page_url (class method)">+ (Object) <strong>page_url</strong>(url) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Creates the at? method.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#radio-class_method" title="radio (class method)">+ (Object) <strong>radio</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each radio() defined in the page object these methods are added: *  -
Returns the radio.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#radios-class_method" title="radios (class method)">+ (Object) <strong>radios</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each radios() defined in the page object these methods are added: *  -
Returns an array of matching radios.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#select-class_method" title="select (class method)">+ (Object) <strong>select</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each select() defined in the page object these methods are added: *  -
Returns the select.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#selects-class_method" title="selects (class method)">+ (Object) <strong>selects</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each selects() defined in the page object these methods are added: *  -
Returns an array of matching selects.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#span-class_method" title="span (class method)">+ (Object) <strong>span</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each span() defined in the page object these methods are added: *  -
Returns the first matching span.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#spans-class_method" title="spans (class method)">+ (Object) <strong>spans</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each spans() defined in the page object these methods are added: *  -
Returns an array of matching spans.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#table-class_method" title="table (class method)">+ (Object) <strong>table</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each table() defined in the page object these methods are added: *  -
Returns the table.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#table_cell-class_method" title="table_cell (class method)">+ (Object) <strong>table_cell</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each table_cell() defined in the page object these methods are added: *
- Returns the table_cell.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#table_cells-class_method" title="table_cells (class method)">+ (Object) <strong>table_cells</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each table_cells() defined in the page object these methods are added:
*  - Returns an array of matching table_cells.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#table_section-class_method" title="table_section (class method)">+ (Object) <strong>table_section</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each table_section() defined in the page object these methods are
added: *  - Returns the table_section.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#table_sections-class_method" title="table_sections (class method)">+ (Object) <strong>table_sections</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each table_sections() defined in the page object these methods are
added: *  - Returns an array of matching table_sections.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#tables-class_method" title="tables (class method)">+ (Object) <strong>tables</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each tables() defined in the page object these methods are added: *  -
Returns an array of matching tables.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#td-class_method" title="td (class method)">+ (Object) <strong>td</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each td() defined in the page object these methods are added: *  -
Returns the td.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#tds-class_method" title="tds (class method)">+ (Object) <strong>tds</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each tds() defined in the page object these methods are added: *  -
Returns an array of matching tds.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#text_area-class_method" title="text_area (class method)">+ (Object) <strong>text_area</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each text_area() defined in the page object these methods are added: * 
- Returns the text_area.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#text_areas-class_method" title="text_areas (class method)">+ (Object) <strong>text_areas</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each text_areas() defined in the page object these methods are added: *
- Returns an array of matching text_areas.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#text_field-class_method" title="text_field (class method)">+ (Object) <strong>text_field</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each text_field() defined in the page object these methods are added: *
- Returns the text_field.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#text_fields-class_method" title="text_fields (class method)">+ (Object) <strong>text_fields</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each text_fields() defined in the page object these methods are added:
*  - Returns an array of matching text_fields.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#title-class_method" title="title (class method)">+ (Object) <strong>title</strong>(title) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Creates the has_expected_title? method to each page object.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#tr-class_method" title="tr (class method)">+ (Object) <strong>tr</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each table_row() defined in the page object these methods are added: * 
- Returns the table_row.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#trs-class_method" title="trs (class method)">+ (Object) <strong>trs</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each table_rows() defined in the page object these methods are added: *
- Returns an array of matching table_rows.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#ul-class_method" title="ul (class method)">+ (Object) <strong>ul</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each ul() defined in the page object these methods are added: *  -
Returns the first matching ul.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#uls-class_method" title="uls (class method)">+ (Object) <strong>uls</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each uls() defined in the page object these methods are added: *  -
Returns an array of matching uls.</p>
</div></span>
  
</li>

      
    </ul>
  
    <h2>
      Instance Method Summary
      <small>(<a href="#" class="summary_toggle">collapse</a>)</small>
    </h2>

    <ul class="summary">
      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#initialize-instance_method" title="#initialize (instance method)">- (BasePage) <strong>initialize</strong>(browser) </a>
    

    
  </span>
  
  
    <span class="note title constructor">constructor</span>
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Initializes a page, verifies title, url, and expected element exist prior
to continuing.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#method_missing-instance_method" title="#method_missing (instance method)">- (Object) <strong>method_missing</strong>(sym, *args, &amp;block) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Called when a method is not defined by GenericBasePage.</p>
</div></span>
  
</li>

      
    </ul>
  

<div id="constructor_details" class="method_details_list">
  <h2>Constructor Details</h2>
  
    <div class="method_details first">
  <h3 class="signature first" id="initialize-instance_method">
  
    - (<tt><span class='object_link'><a href="" title="BasePage (class)">BasePage</a></span></tt>) <strong>initialize</strong>(browser) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Initializes a page, verifies title, url, and expected element exist prior
to continuing.</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


5
6
7
8
9
10</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 5</span>

<span class='kw'>def</span> <span class='id identifier rubyid_initialize'>initialize</span><span class='lparen'>(</span><span class='id identifier rubyid_browser'>browser</span><span class='rparen'>)</span>
  <span class='ivar'>@browser</span> <span class='op'>=</span> <span class='id identifier rubyid_browser'>browser</span>
  <span class='id identifier rubyid_expected_element'>expected_element</span> <span class='kw'>if</span> <span class='id identifier rubyid_respond_to?'>respond_to?</span> <span class='symbol'>:expected_element</span>
  <span class='id identifier rubyid_at?'>at?</span> <span class='kw'>if</span> <span class='id identifier rubyid_respond_to?'>respond_to?</span> <span class='symbol'>:at?</span>
  <span class='id identifier rubyid_has_expected_title?'>has_expected_title?</span> <span class='kw'>if</span> <span class='id identifier rubyid_respond_to?'>respond_to?</span> <span class='symbol'>:has_expected_title?</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
  
</div>
<div id="method_missing_details" class="method_details_list">
  <h2>Dynamic Method Handling</h2>
  <p class="notice this">
    This class handles dynamic methods through the <tt>method_missing</tt> method
    
  </p>
  
    <div class="method_details first">
  <h3 class="signature first" id="method_missing-instance_method">
  
    - (<tt>Object</tt>) <strong>method_missing</strong>(sym, *args, &amp;block) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Called when a method is not defined by GenericBasePage.  Sends the call up
to Selenium</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


13
14
15</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 13</span>

<span class='kw'>def</span> <span class='id identifier rubyid_method_missing'>method_missing</span> <span class='id identifier rubyid_sym'>sym</span><span class='comma'>,</span> <span class='op'>*</span><span class='id identifier rubyid_args'>args</span><span class='comma'>,</span> <span class='op'>&amp;</span><span class='id identifier rubyid_block'>block</span>
  <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_send'>send</span> <span class='id identifier rubyid_sym'>sym</span><span class='comma'>,</span> <span class='op'>*</span><span class='id identifier rubyid_args'>args</span><span class='comma'>,</span> <span class='op'>&amp;</span><span class='id identifier rubyid_block'>block</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
  
</div>


  <div id="class_method_details" class="method_details_list">
    <h2>Class Method Details</h2>

    
      <div class="method_details first">
  <h3 class="signature first" id="area-class_method">
  
    + (<tt>Object</tt>) <strong>area</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each area() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the area</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new area.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new area.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


64
65
66
67
68</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 64</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_area'>area</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_area'>area</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="areas-class_method">
  
    + (<tt>Object</tt>) <strong>areas</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each areas() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching areas</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new area.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new area.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


295
296
297
298
299</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 295</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_areas'>areas</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_areas'>areas</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="button-class_method">
  
    + (<tt>Object</tt>) <strong>button</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each button() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the button</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new button.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new button.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


74
75
76
77
78</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 74</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_button'>button</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_button'>button</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="buttons-class_method">
  
    + (<tt>Object</tt>) <strong>buttons</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each buttons() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching buttons</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new button.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new button.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


305
306
307
308
309</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 305</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_buttons'>buttons</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_buttons'>buttons</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="checkbox-class_method">
  
    + (<tt>Object</tt>) <strong>checkbox</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each checkbox() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the checkbox</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new checkbox.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new checkbox.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


84
85
86
87
88</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 84</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_checkbox'>checkbox</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_checkbox'>checkbox</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="checkboxes-class_method">
  
    + (<tt>Object</tt>) <strong>checkboxes</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each checkboxes() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching checkboxes</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new checkbox.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new checkbox.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


315
316
317
318
319</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 315</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_checkboxes'>checkboxes</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_checkboxes'>checkboxes</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="div-class_method">
  
    + (<tt>Object</tt>) <strong>div</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each div() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the first matching div</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new div.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new div.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


655
656
657
658
659</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 655</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_div'>div</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_div'>div</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="divs-class_method">
  
    + (<tt>Object</tt>) <strong>divs</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each divs() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching divs</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new divs.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new divs.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


665
666
667
668
669</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 665</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_divs'>divs</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_divs'>divs</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="dlist-class_method">
  
    + (<tt>Object</tt>) <strong>dlist</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each dlist() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the dlist</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new dlist.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new dlist.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


94
95
96
97
98</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 94</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_dlist'>dlist</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_dlist'>dlist</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="dlists-class_method">
  
    + (<tt>Object</tt>) <strong>dlists</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each dlists() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching dlists</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new dlist.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new dlist.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


325
326
327
328
329</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 325</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_dlists'>dlists</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_dlists'>dlists</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="dropdown-class_method">
  
    + (<tt>Object</tt>) <strong>dropdown</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each dropdown() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the first matching dropdown</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new dropdown.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new dropdown.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


735
736
737
738
739</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 735</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_dropdown'>dropdown</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_select'>select</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="dropdowns-class_method">
  
    + (<tt>Object</tt>) <strong>dropdowns</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each dropdowns() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching dropdowns</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new dropdowns.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new dropdowns.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


745
746
747
748
749</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 745</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_dropdowns'>dropdowns</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_selects'>selects</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="element-class_method">
  
    + (<tt>Object</tt>) <strong>element</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each element() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the element</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new element.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new element.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


54
55
56
57
58</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 54</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_element'>element</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_element'>element</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="elements-class_method">
  
    + (<tt>Object</tt>) <strong>elements</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each elements() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching elements</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new element.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new element.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


285
286
287
288
289</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 285</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_elements'>elements</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_elements'>elements</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="expected_element-class_method">
  
    + (<tt>Object</tt>) <strong>expected_element</strong>(type, identifier, timeout = Watir.default_timeout) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Creates the expected_element? method to each page object.  Waits until the
the element from the the page object is present.  If it doesn&#39;t, raise
an exception.</p>


  </div>
</div>
<div class="tags">
  
  <div class="examples">
    <p class="tag_title">Examples:</p>
    
      
      <pre class="example code"><code><span class='id identifier rubyid_expected_element'>expected_element</span><span class='lparen'>(</span><span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>link</span><span class='tstring_end'>&#39;</span></span><span class='comma'>,</span> <span class='lbrace'>{</span><span class='label'>css:</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>a.button.save</span><span class='tstring_end'>&#39;</span></span><span class='comma'>,</span> <span class='label'>index:</span> <span class='int'>0</span><span class='rbrace'>}</span><span class='comma'>,</span> <span class='int'>15</span><span class='rparen'>)</span></code></pre>
    
  </div>
<p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>type</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The expected element type.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>identifier</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>Information to find the expected element.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>timeout</span>
      
      
        <span class='type'>(<tt>Integer</tt>)</span>
      
      
        <em class="default">(defaults to: <tt>Watir.default_timeout</tt>)</em>
      
      
        &mdash;
        <div class='inline'>
<p>The length of time to wait before timeout.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


32
33
34
35
36</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 32</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_expected_element'>expected_element</span><span class='lparen'>(</span><span class='id identifier rubyid_type'>type</span><span class='comma'>,</span> <span class='id identifier rubyid_identifier'>identifier</span><span class='comma'>,</span> <span class='id identifier rubyid_timeout'>timeout</span><span class='op'>=</span><span class='const'>Watir</span><span class='period'>.</span><span class='id identifier rubyid_default_timeout'>default_timeout</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>expected_element</span><span class='tstring_end'>&#39;</span></span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_send'>send</span><span class='lparen'>(</span><span class='tstring'><span class='tstring_beg'>&quot;</span><span class='embexpr_beg'>#{</span><span class='id identifier rubyid_type'>type</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span><span class='embexpr_end'>}</span><span class='tstring_end'>&quot;</span></span><span class='comma'>,</span> <span class='id identifier rubyid_identifier'>identifier</span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_wait_until_present'>wait_until_present</span> <span class='id identifier rubyid_timeout'>timeout</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="file_field-class_method">
  
    + (<tt>Object</tt>) <strong>file_field</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each file_field() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the file_field</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new file_field.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new file_field.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


104
105
106
107
108</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 104</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_file_field'>file_field</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_file_field'>file_field</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="file_fields-class_method">
  
    + (<tt>Object</tt>) <strong>file_fields</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each file_fields() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching file_fields</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new file_field.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new file_field.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


335
336
337
338
339</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 335</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_file_fields'>file_fields</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_file_fields'>file_fields</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="font-class_method">
  
    + (<tt>Object</tt>) <strong>font</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each font() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the font</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new font.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new font.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


114
115
116
117
118</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 114</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_font'>font</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_font'>font</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="fonts-class_method">
  
    + (<tt>Object</tt>) <strong>fonts</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each fonts() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching fonts</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new font.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new font.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


345
346
347
348
349</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 345</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_fonts'>fonts</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_fonts'>fonts</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="form-class_method">
  
    + (<tt>Object</tt>) <strong>form</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each form() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the form</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new form.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new form.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


124
125
126
127
128</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 124</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_form'>form</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_form'>form</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="forms-class_method">
  
    + (<tt>Object</tt>) <strong>forms</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each forms() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching forms</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new form.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new form.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


355
356
357
358
359</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 355</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_forms'>forms</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_forms'>forms</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="h1-class_method">
  
    + (<tt>Object</tt>) <strong>h1</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each h1() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the first matching h1</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new h1.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new h1.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


515
516
517
518
519</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 515</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_h1'>h1</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_h1'>h1</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="h1s-class_method">
  
    + (<tt>Object</tt>) <strong>h1s</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each h1s() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching h1s</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new h1s.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new h1s.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


525
526
527
528
529</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 525</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_h1s'>h1s</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_h1s'>h1s</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="h2-class_method">
  
    + (<tt>Object</tt>) <strong>h2</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each h1() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the first matching h2</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new h2.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new h2.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


535
536
537
538
539</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 535</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_h2'>h2</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_h2'>h2</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="h2s-class_method">
  
    + (<tt>Object</tt>) <strong>h2s</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each h2s() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching h2s</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new h2s.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new h2s.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


545
546
547
548
549</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 545</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_h2s'>h2s</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_h2s'>h2s</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="h3-class_method">
  
    + (<tt>Object</tt>) <strong>h3</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each h3() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the first matching h3</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new h3.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new h3.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


555
556
557
558
559</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 555</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_h3'>h3</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_h3'>h3</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="h3s-class_method">
  
    + (<tt>Object</tt>) <strong>h3s</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each h3s() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching h3s</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new h3s.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new h3s.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


565
566
567
568
569</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 565</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_h3s'>h3s</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_h3s'>h3s</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="h4-class_method">
  
    + (<tt>Object</tt>) <strong>h4</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each h4() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the first matching h4</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new h4.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new h4.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


575
576
577
578
579</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 575</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_h4'>h4</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_h4'>h4</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="h4s-class_method">
  
    + (<tt>Object</tt>) <strong>h4s</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each h4s() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching h4s</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new h4s.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new h4s.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


585
586
587
588
589</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 585</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_h4s'>h4s</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_h4s'>h4s</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="h5-class_method">
  
    + (<tt>Object</tt>) <strong>h5</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each h5() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the first matching h5</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new h5.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new h5.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


595
596
597
598
599</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 595</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_h5'>h5</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_h5'>h5</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="h5s-class_method">
  
    + (<tt>Object</tt>) <strong>h5s</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each h5s() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching h5s</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new h5s.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new h5s.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


605
606
607
608
609</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 605</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_h5s'>h5s</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_h5s'>h5s</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="h7-class_method">
  
    + (<tt>Object</tt>) <strong>h7</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each h7() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the first matching h7</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new h7.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new h7.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


615
616
617
618
619</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 615</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_h7'>h7</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_h7'>h7</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="h7s-class_method">
  
    + (<tt>Object</tt>) <strong>h7s</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each h7s() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching h7s</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new h7s.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new h7s.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


625
626
627
628
629</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 625</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_h7s'>h7s</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_h7s'>h7s</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="hidden-class_method">
  
    + (<tt>Object</tt>) <strong>hidden</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each hidden() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the hidden</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new hidden.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new hidden.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


134
135
136
137
138</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 134</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_hidden'>hidden</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_hidden'>hidden</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="hiddens-class_method">
  
    + (<tt>Object</tt>) <strong>hiddens</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each hiddens() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching hiddens</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new hidden.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new hidden.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


365
366
367
368
369</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 365</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_hiddens'>hiddens</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_hiddens'>hiddens</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="iframe-class_method">
  
    + (<tt>Object</tt>) <strong>iframe</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each iframe() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the iframe</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new iframe.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new iframe.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


144
145
146
147
148</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 144</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_iframe'>iframe</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_iframe'>iframe</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="iframes-class_method">
  
    + (<tt>Object</tt>) <strong>iframes</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each iframes() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching iframes</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new iframe.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new iframe.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


375
376
377
378
379</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 375</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_iframes'>iframes</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_iframes'>iframes</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="image-class_method">
  
    + (<tt>Object</tt>) <strong>image</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each image() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the image</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new image.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new image.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


154
155
156
157
158</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 154</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_image'>image</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_image'>image</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="images-class_method">
  
    + (<tt>Object</tt>) <strong>images</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each images() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching images</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new image.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new image.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


385
386
387
388
389</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 385</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_images'>images</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_images'>images</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="input-class_method">
  
    + (<tt>Object</tt>) <strong>input</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each input() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the input</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new input.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new input.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


164
165
166
167
168</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 164</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_input'>input</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_input'>input</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="inputs-class_method">
  
    + (<tt>Object</tt>) <strong>inputs</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each inputs() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching inputs</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new input.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new input.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


395
396
397
398
399</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 395</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_inputs'>inputs</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_inputs'>inputs</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="li-class_method">
  
    + (<tt>Object</tt>) <strong>li</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each li() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the first matching li</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new li.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new li.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


695
696
697
698
699</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 695</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_li'>li</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_li'>li</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="link-class_method">
  
    + (<tt>Object</tt>) <strong>link</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each link() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the link</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new link.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new link.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


174
175
176
177
178</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 174</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_link'>link</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_link'>link</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="links-class_method">
  
    + (<tt>Object</tt>) <strong>links</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each links() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching links</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new link.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new link.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


405
406
407
408
409</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 405</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_links'>links</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_links'>links</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="lis-class_method">
  
    + (<tt>Object</tt>) <strong>lis</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each lis() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching lis</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new lis.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new lis.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


705
706
707
708
709</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 705</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_lis'>lis</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_lis'>lis</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="option-class_method">
  
    + (<tt>Object</tt>) <strong>option</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each option() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the option</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new option.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new option.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


184
185
186
187
188</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 184</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_option'>option</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_option'>option</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="options-class_method">
  
    + (<tt>Object</tt>) <strong>options</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each options() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching options</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new option.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new option.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


415
416
417
418
419</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 415</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_options'>options</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_options'>options</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="page_url-class_method">
  
    + (<tt>Object</tt>) <strong>page_url</strong>(url) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Creates the at? method.  The dynamic method checks if the page url matches
the page object url.</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>url</span>
      
      
        <span class='type'>(<tt>String</tt>, <tt>Regexp</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The expected URL of the page</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


19
20
21
22
23</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 19</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_page_url'>page_url</span><span class='lparen'>(</span><span class='id identifier rubyid_url'>url</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>at?</span><span class='tstring_end'>&#39;</span></span> <span class='kw'>do</span>
    <span class='gvar'>$browser</span><span class='period'>.</span><span class='id identifier rubyid_wait_until'>wait_until</span><span class='lparen'>(</span><span class='kw'>nil</span><span class='comma'>,</span> <span class='tstring'><span class='tstring_beg'>&quot;</span><span class='tstring_content'>Expected URL = </span><span class='embexpr_beg'>#{</span><span class='id identifier rubyid_url'>url</span><span class='embexpr_end'>}</span><span class='tstring_content'>, actual URL = </span><span class='embexpr_beg'>#{</span><span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_url'>url</span><span class='embexpr_end'>}</span><span class='tstring_end'>&quot;</span></span><span class='rparen'>)</span> <span class='lbrace'>{</span> <span class='id identifier rubyid_url'>url</span><span class='period'>.</span><span class='id identifier rubyid_kind_of?'>kind_of?</span><span class='lparen'>(</span><span class='const'>Regexp</span><span class='rparen'>)</span> <span class='op'>?</span> <span class='id identifier rubyid_url'>url</span> <span class='op'>=~</span> <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_url'>url</span> <span class='op'>:</span> <span class='id identifier rubyid_url'>url</span> <span class='op'>==</span> <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_url'>url</span> <span class='rbrace'>}</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="radio-class_method">
  
    + (<tt>Object</tt>) <strong>radio</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each radio() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the radio</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new radio.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new radio.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


194
195
196
197
198</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 194</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_radio'>radio</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_radio'>radio</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="radios-class_method">
  
    + (<tt>Object</tt>) <strong>radios</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each radios() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching radios</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new radio.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new radio.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


425
426
427
428
429</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 425</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_radios'>radios</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_radios'>radios</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="select-class_method">
  
    + (<tt>Object</tt>) <strong>select</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each select() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the select</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new select.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new select.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


204
205
206
207
208</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 204</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_select'>select</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_select'>select</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="selects-class_method">
  
    + (<tt>Object</tt>) <strong>selects</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each selects() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching selects</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new select.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new select.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


435
436
437
438
439</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 435</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_selects'>selects</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_selects'>selects</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="span-class_method">
  
    + (<tt>Object</tt>) <strong>span</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each span() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the first matching span</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new span.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new span.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


755
756
757
758
759</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 755</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_span'>span</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_span'>span</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="spans-class_method">
  
    + (<tt>Object</tt>) <strong>spans</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each spans() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching spans</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new spans.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new spans.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


765
766
767
768
769</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 765</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_spans'>spans</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_spans'>spans</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="table-class_method">
  
    + (<tt>Object</tt>) <strong>table</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each table() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the table</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new table.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new table.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


214
215
216
217
218</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 214</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_table'>table</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_table'>table</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="table_cell-class_method">
  
    + (<tt>Object</tt>) <strong>table_cell</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each table_cell() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the table_cell</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new table_cell.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new table_cell.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


224
225
226
227
228</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 224</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_table_cell'>table_cell</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_table_cell'>table_cell</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="table_cells-class_method">
  
    + (<tt>Object</tt>) <strong>table_cells</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each table_cells() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching table_cells</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new table_cell.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new table_cell.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


455
456
457
458
459</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 455</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_table_cells'>table_cells</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_table_cells'>table_cells</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="table_section-class_method">
  
    + (<tt>Object</tt>) <strong>table_section</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each table_section() defined in the page object these methods are
added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the table_section</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new table_section.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new table_section.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


254
255
256
257
258</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 254</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_table_section'>table_section</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_table_section'>table_section</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="table_sections-class_method">
  
    + (<tt>Object</tt>) <strong>table_sections</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each table_sections() defined in the page object these methods are
added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching table_sections</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new table_section.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new table_section.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


485
486
487
488
489</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 485</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_table_sections'>table_sections</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_table_sections'>table_sections</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="tables-class_method">
  
    + (<tt>Object</tt>) <strong>tables</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each tables() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching tables</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new table.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new table.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


445
446
447
448
449</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 445</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_tables'>tables</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_tables'>tables</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="td-class_method">
  
    + (<tt>Object</tt>) <strong>td</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each td() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the td</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new td.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


233
234
235
236
237</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 233</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_td'>td</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_td'>td</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="tds-class_method">
  
    + (<tt>Object</tt>) <strong>tds</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each tds() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching tds</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new td.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new td.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


465
466
467
468
469</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 465</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_tds'>tds</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_tds'>tds</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="text_area-class_method">
  
    + (<tt>Object</tt>) <strong>text_area</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each text_area() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the text_area</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new text_area.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new text_area.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


264
265
266
267
268</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 264</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_text_area'>text_area</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_textarea'>textarea</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="text_areas-class_method">
  
    + (<tt>Object</tt>) <strong>text_areas</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each text_areas() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching text_areas</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new text_area.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new text_area.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


495
496
497
498
499</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 495</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_text_areas'>text_areas</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_textareas'>textareas</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="text_field-class_method">
  
    + (<tt>Object</tt>) <strong>text_field</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each text_field() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the text_field</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new text_field.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new text_field.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


274
275
276
277
278</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 274</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_text_field'>text_field</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_text_field'>text_field</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="text_fields-class_method">
  
    + (<tt>Object</tt>) <strong>text_fields</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each text_fields() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching text_fields</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new text_field.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new text_field.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


505
506
507
508
509</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 505</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_text_fields'>text_fields</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_text_fields'>text_fields</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="title-class_method">
  
    + (<tt>Object</tt>) <strong>title</strong>(title) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Creates the has_expected_title? method to each page object.  Verifies the
title matches the given title from the page object.  If it doesn&#39;t,
raise an exception.</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>title</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The head title of page</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


41
42
43
44
45</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 41</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_title'>title</span><span class='lparen'>(</span><span class='id identifier rubyid_title'>title</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>has_expected_title?</span><span class='tstring_end'>&#39;</span></span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_wait_until'>wait_until</span><span class='lparen'>(</span><span class='kw'>nil</span><span class='comma'>,</span> <span class='tstring'><span class='tstring_beg'>&quot;</span><span class='tstring_content'>Expected title = &#39;</span><span class='embexpr_beg'>#{</span><span class='id identifier rubyid_title'>title</span><span class='embexpr_end'>}</span><span class='tstring_content'>&#39; actual title = &#39;</span><span class='embexpr_beg'>#{</span><span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_title'>title</span><span class='embexpr_end'>}</span><span class='tstring_content'>&#39;</span><span class='tstring_end'>&quot;</span></span><span class='rparen'>)</span> <span class='lbrace'>{</span><span class='id identifier rubyid_title'>title</span><span class='period'>.</span><span class='id identifier rubyid_kind_of?'>kind_of?</span><span class='lparen'>(</span><span class='const'>Regexp</span><span class='rparen'>)</span> <span class='op'>?</span> <span class='id identifier rubyid_title'>title</span> <span class='op'>=~</span> <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_title'>title</span> <span class='op'>:</span> <span class='id identifier rubyid_title'>title</span> <span class='op'>==</span> <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_title'>title</span><span class='rbrace'>}</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="tr-class_method">
  
    + (<tt>Object</tt>) <strong>tr</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each table_row() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the table_row</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new table_row.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new table_row.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


243
244
245
246
247</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 243</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_tr'>tr</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_tr'>tr</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="trs-class_method">
  
    + (<tt>Object</tt>) <strong>trs</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each table_rows() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching table_rows</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new table_row.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new table_row.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


475
476
477
478
479</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 475</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_trs'>trs</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_trs'>trs</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="ul-class_method">
  
    + (<tt>Object</tt>) <strong>ul</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each ul() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the first matching ul</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new ul.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new ul.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


675
676
677
678
679</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 675</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_ul'>ul</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_ul'>ul</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="uls-class_method">
  
    + (<tt>Object</tt>) <strong>uls</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each uls() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns an array of matching uls</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new uls.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector for the new uls.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


685
686
687
688
689</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/base_page.rb', line 685</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_uls'>uls</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='ivar'>@browser</span><span class='period'>.</span><span class='id identifier rubyid_uls'>uls</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
  </div>


<h1>Class: LoginPage
  
  
  
</h1>

<dl class="box">
  
    <dt class="r1">Inherits:</dt>
    <dd class="r1">
      <span class="inheritName"><span class='object_link'><a href="" title="BasePage (class)">BasePage</a></span></span>
      
        <ul class="fullTree">
          <li>Object</li>
          
            <li class="next"><span class='object_link'><a href="" title="BasePage (class)">BasePage</a></span></li>
          
            <li class="next">LoginPage</li>
          
        </ul>
        <a href="#" class="inheritanceTree">show all</a>
      
      </dd>
    
  
  
    
  
    
  
  
  
    <dt class="r2 last">Defined in:</dt>
    <dd class="r2 last">pages/login_page.rb</dd>
  
</dl>
<div class="clear"></div>

<h2>Overview</h2><div class="docstring">
  <div class="discussion">
    
<p>Object representing the Login Page</p>


  </div>
</div>
<div class="tags">
  

</div>







  
  
  
  
  
  
  <h2>Method Summary</h2>
  
  <h3 class="inherited">Methods inherited from <span class='object_link'><a href="" title="BasePage (class)">BasePage</a></span></h3>
  <p class="inherited"><span class='object_link'><a href="#area-class_method" title="BasePage.area (method)">area</a></span>, <span class='object_link'><a href="#areas-class_method" title="BasePage.areas (method)">areas</a></span>, <span class='object_link'><a href="#button-class_method" title="BasePage.button (method)">button</a></span>, <span class='object_link'><a href="#buttons-class_method" title="BasePage.buttons (method)">buttons</a></span>, <span class='object_link'><a href="#checkbox-class_method" title="BasePage.checkbox (method)">checkbox</a></span>, <span class='object_link'><a href="#checkboxes-class_method" title="BasePage.checkboxes (method)">checkboxes</a></span>, <span class='object_link'><a href="#div-class_method" title="BasePage.div (method)">div</a></span>, <span class='object_link'><a href="#divs-class_method" title="BasePage.divs (method)">divs</a></span>, <span class='object_link'><a href="#dlist-class_method" title="BasePage.dlist (method)">dlist</a></span>, <span class='object_link'><a href="#dlists-class_method" title="BasePage.dlists (method)">dlists</a></span>, <span class='object_link'><a href="#dropdown-class_method" title="BasePage.dropdown (method)">dropdown</a></span>, <span class='object_link'><a href="#dropdowns-class_method" title="BasePage.dropdowns (method)">dropdowns</a></span>, <span class='object_link'><a href="#element-class_method" title="BasePage.element (method)">element</a></span>, <span class='object_link'><a href="#elements-class_method" title="BasePage.elements (method)">elements</a></span>, <span class='object_link'><a href="#expected_element-class_method" title="BasePage.expected_element (method)">expected_element</a></span>, <span class='object_link'><a href="#file_field-class_method" title="BasePage.file_field (method)">file_field</a></span>, <span class='object_link'><a href="#file_fields-class_method" title="BasePage.file_fields (method)">file_fields</a></span>, <span class='object_link'><a href="#font-class_method" title="BasePage.font (method)">font</a></span>, <span class='object_link'><a href="#fonts-class_method" title="BasePage.fonts (method)">fonts</a></span>, <span class='object_link'><a href="#form-class_method" title="BasePage.form (method)">form</a></span>, <span class='object_link'><a href="#forms-class_method" title="BasePage.forms (method)">forms</a></span>, <span class='object_link'><a href="#h1-class_method" title="BasePage.h1 (method)">h1</a></span>, <span class='object_link'><a href="#h1s-class_method" title="BasePage.h1s (method)">h1s</a></span>, <span class='object_link'><a href="#h2-class_method" title="BasePage.h2 (method)">h2</a></span>, <span class='object_link'><a href="#h2s-class_method" title="BasePage.h2s (method)">h2s</a></span>, <span class='object_link'><a href="#h3-class_method" title="BasePage.h3 (method)">h3</a></span>, <span class='object_link'><a href="#h3s-class_method" title="BasePage.h3s (method)">h3s</a></span>, <span class='object_link'><a href="#h4-class_method" title="BasePage.h4 (method)">h4</a></span>, <span class='object_link'><a href="#h4s-class_method" title="BasePage.h4s (method)">h4s</a></span>, <span class='object_link'><a href="#h5-class_method" title="BasePage.h5 (method)">h5</a></span>, <span class='object_link'><a href="#h5s-class_method" title="BasePage.h5s (method)">h5s</a></span>, <span class='object_link'><a href="#h7-class_method" title="BasePage.h7 (method)">h7</a></span>, <span class='object_link'><a href="#h7s-class_method" title="BasePage.h7s (method)">h7s</a></span>, <span class='object_link'><a href="#hidden-class_method" title="BasePage.hidden (method)">hidden</a></span>, <span class='object_link'><a href="#hiddens-class_method" title="BasePage.hiddens (method)">hiddens</a></span>, <span class='object_link'><a href="#iframe-class_method" title="BasePage.iframe (method)">iframe</a></span>, <span class='object_link'><a href="#iframes-class_method" title="BasePage.iframes (method)">iframes</a></span>, <span class='object_link'><a href="#image-class_method" title="BasePage.image (method)">image</a></span>, <span class='object_link'><a href="#images-class_method" title="BasePage.images (method)">images</a></span>, <span class='object_link'><a href="#initialize-instance_method" title="BasePage#initialize (method)">#initialize</a></span>, <span class='object_link'><a href="#input-class_method" title="BasePage.input (method)">input</a></span>, <span class='object_link'><a href="#inputs-class_method" title="BasePage.inputs (method)">inputs</a></span>, <span class='object_link'><a href="#li-class_method" title="BasePage.li (method)">li</a></span>, <span class='object_link'><a href="#link-class_method" title="BasePage.link (method)">link</a></span>, <span class='object_link'><a href="#links-class_method" title="BasePage.links (method)">links</a></span>, <span class='object_link'><a href="#lis-class_method" title="BasePage.lis (method)">lis</a></span>, <span class='object_link'><a href="#method_missing-instance_method" title="BasePage#method_missing (method)">#method_missing</a></span>, <span class='object_link'><a href="#option-class_method" title="BasePage.option (method)">option</a></span>, <span class='object_link'><a href="#options-class_method" title="BasePage.options (method)">options</a></span>, <span class='object_link'><a href="#page_url-class_method" title="BasePage.page_url (method)">page_url</a></span>, <span class='object_link'><a href="#radio-class_method" title="BasePage.radio (method)">radio</a></span>, <span class='object_link'><a href="#radios-class_method" title="BasePage.radios (method)">radios</a></span>, <span class='object_link'><a href="#select-class_method" title="BasePage.select (method)">select</a></span>, <span class='object_link'><a href="#selects-class_method" title="BasePage.selects (method)">selects</a></span>, <span class='object_link'><a href="#span-class_method" title="BasePage.span (method)">span</a></span>, <span class='object_link'><a href="#spans-class_method" title="BasePage.spans (method)">spans</a></span>, <span class='object_link'><a href="#table-class_method" title="BasePage.table (method)">table</a></span>, <span class='object_link'><a href="#table_cell-class_method" title="BasePage.table_cell (method)">table_cell</a></span>, <span class='object_link'><a href="#table_cells-class_method" title="BasePage.table_cells (method)">table_cells</a></span>, <span class='object_link'><a href="#table_section-class_method" title="BasePage.table_section (method)">table_section</a></span>, <span class='object_link'><a href="#table_sections-class_method" title="BasePage.table_sections (method)">table_sections</a></span>, <span class='object_link'><a href="#tables-class_method" title="BasePage.tables (method)">tables</a></span>, <span class='object_link'><a href="#td-class_method" title="BasePage.td (method)">td</a></span>, <span class='object_link'><a href="#tds-class_method" title="BasePage.tds (method)">tds</a></span>, <span class='object_link'><a href="#text_area-class_method" title="BasePage.text_area (method)">text_area</a></span>, <span class='object_link'><a href="#text_areas-class_method" title="BasePage.text_areas (method)">text_areas</a></span>, <span class='object_link'><a href="#text_field-class_method" title="BasePage.text_field (method)">text_field</a></span>, <span class='object_link'><a href="#text_fields-class_method" title="BasePage.text_fields (method)">text_fields</a></span>, <span class='object_link'><a href="#title-class_method" title="BasePage.title (method)">title</a></span>, <span class='object_link'><a href="#tr-class_method" title="BasePage.tr (method)">tr</a></span>, <span class='object_link'><a href="#trs-class_method" title="BasePage.trs (method)">trs</a></span>, <span class='object_link'><a href="#ul-class_method" title="BasePage.ul (method)">ul</a></span>, <span class='object_link'><a href="#uls-class_method" title="BasePage.uls (method)">uls</a></span></p>
<div id="constructor_details" class="method_details_list">
  <h2>Constructor Details</h2>
  
    <p class="notice">This class inherits a constructor from <span class='object_link'><a href="#initialize-instance_method" title="BasePage#initialize (method)">BasePage</a></span></p>
  
</div>
<div id="method_missing_details" class="method_details_list">
  <h2>Dynamic Method Handling</h2>
  <p class="notice super">
    This class handles dynamic methods through the <tt>method_missing</tt> method
    
      in the class <span class='object_link'><a href="#method_missing-instance_method" title="BasePage#method_missing (method)">BasePage</a></span>
    
  </p>
  
</div>



<h1>Class: BaseModal
  
  
  
</h1>

<dl class="box">
  
    <dt class="r1">Inherits:</dt>
    <dd class="r1">
      <span class="inheritName">Object</span>
      
        <ul class="fullTree">
          <li>Object</li>
          
            <li class="next">BaseModal</li>
          
        </ul>
        <a href="#" class="inheritanceTree">show all</a>
      
      </dd>
    
  
  
    
  
    
  
  
  
    <dt class="r2 last">Defined in:</dt>
    <dd class="r2 last">modals/base_modal.rb</dd>
  
</dl>
<div class="clear"></div>

<h2>Overview</h2><div class="docstring">
  <div class="discussion">
    
<p>Base object for all modals</p>


  </div>
</div>
<div class="tags">
  

</div><div id="subclasses">
  <h2>Direct Known Subclasses</h2>
  <p class="children"><span class='object_link'><a href="" title="AddPlayersModal (class)">AddPlayersModal</a></span>, <span class='object_link'><a href="" title="RemovePlayersModal (class)">RemovePlayersModal</a></span></p>
</div>







  
    <h2>
      Instance Method Summary
      <small>(<a href="#" class="summary_toggle">collapse</a>)</small>
    </h2>

    <ul class="summary">
      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#exist%3F-instance_method" title="#exist? (instance method)">- (Boolean) <strong>exist?</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Does the modal exist?.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#exit-instance_method" title="#exit (instance method)">- (Object) <strong>exit</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Clicks to top right &#39;x&#39; to close the modal.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#initialize-instance_method" title="#initialize (instance method)">- (BaseModal) <strong>initialize</strong>(selector) </a>
    

    
  </span>
  
  
    <span class="note title constructor">constructor</span>
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Initializes the modal.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#present%3F-instance_method" title="#present? (instance method)">- (Boolean) <strong>present?</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Is the modal present?.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#visible%3F-instance_method" title="#visible? (instance method)">- (Boolean) <strong>visible?</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Is the modal visible?.</p>
</div></span>
  
</li>

      
    </ul>
  

<div id="constructor_details" class="method_details_list">
  <h2>Constructor Details</h2>
  
    <div class="method_details first">
  <h3 class="signature first" id="initialize-instance_method">
  
    - (<tt><span class='object_link'><a href="" title="BaseModal (class)">BaseModal</a></span></tt>) <strong>initialize</strong>(selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Initializes the modal</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


6
7
8</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'modals/base_modal.rb', line 6</span>

<span class='kw'>def</span> <span class='id identifier rubyid_initialize'>initialize</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='ivar'>@selector</span> <span class='op'>=</span> <span class='id identifier rubyid_selector'>selector</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
  
</div>


  <div id="instance_method_details" class="method_details_list">
    <h2>Instance Method Details</h2>

    
      <div class="method_details first">
  <h3 class="signature first" id="exist?-instance_method">
  
    - (<tt>Boolean</tt>) <strong>exist?</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Does the modal exist?</p>


  </div>
</div>
<div class="tags">
  
<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>Boolean</tt>)</span>
      
      
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


24
25
26</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'modals/base_modal.rb', line 24</span>

<span class='kw'>def</span> <span class='id identifier rubyid_exist?'>exist?</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_exist?'>exist?</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="exit-instance_method">
  
    - (<tt>Object</tt>) <strong>exit</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Clicks to top right &#39;x&#39; to close the modal</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


29
30
31</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'modals/base_modal.rb', line 29</span>

<span class='kw'>def</span> <span class='id identifier rubyid_exit'>exit</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_button'>button</span><span class='lparen'>(</span><span class='label'>css:</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>header button</span><span class='tstring_end'>&#39;</span></span><span class='rparen'>)</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="present?-instance_method">
  
    - (<tt>Boolean</tt>) <strong>present?</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Is the modal present?</p>


  </div>
</div>
<div class="tags">
  
<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>Boolean</tt>)</span>
      
      
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


12
13
14</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'modals/base_modal.rb', line 12</span>

<span class='kw'>def</span> <span class='id identifier rubyid_present?'>present?</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_present?'>present?</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="visible?-instance_method">
  
    - (<tt>Boolean</tt>) <strong>visible?</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Is the modal visible?</p>


  </div>
</div>
<div class="tags">
  
<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>Boolean</tt>)</span>
      
      
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


18
19
20</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'modals/base_modal.rb', line 18</span>

<span class='kw'>def</span> <span class='id identifier rubyid_visible?'>visible?</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_when_present'>when_present</span><span class='period'>.</span><span class='id identifier rubyid_visible?'>visible?</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
  </div>


<h1>Class: BaseHelper
  
  
  
</h1>

<dl class="box">
  
    <dt class="r1">Inherits:</dt>
    <dd class="r1">
      <span class="inheritName">Object</span>
      
        <ul class="fullTree">
          <li>Object</li>
          
            <li class="next">BaseHelper</li>
          
        </ul>
        <a href="#" class="inheritanceTree">show all</a>
      
      </dd>
    
  
  
    
  
    
  
  
  
    <dt class="r2 last">Defined in:</dt>
    <dd class="r2 last">helpers/base_helper.rb</dd>
  
</dl>
<div class="clear"></div>

<h2>Overview</h2><div class="docstring">
  <div class="discussion">
    
<p>Base Helper</p>


  </div>
</div>
<div class="tags">
  

</div><div id="subclasses">
  <h2>Direct Known Subclasses</h2>
  <p class="children"><span class='object_link'><a href="" title="RosterPlayerHelper (class)">RosterPlayerHelper</a></span></p>
</div>







  
    <h2>
      Class Method Summary
      <small>(<a href="#" class="summary_toggle">collapse</a>)</small>
    </h2>

    <ul class="summary">
      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#wait_for_success_alert_to_be_present-class_method" title="wait_for_success_alert_to_be_present (class method)">+ (Object) <strong>wait_for_success_alert_to_be_present</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Waits for the success alert to be present.</p>
</div></span>
  
</li>

      
    </ul>
  



  <div id="class_method_details" class="method_details_list">
    <h2>Class Method Details</h2>

    
      <div class="method_details first">
  <h3 class="signature first" id="wait_for_success_alert_to_be_present-class_method">
  
    + (<tt>Object</tt>) <strong>wait_for_success_alert_to_be_present</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Waits for the success alert to be present</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


6
7
8</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'helpers/base_helper.rb', line 6</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_wait_for_success_alert_to_be_present'>wait_for_success_alert_to_be_present</span>
  <span class='gvar'>$browser</span><span class='period'>.</span><span class='id identifier rubyid_wait_until'>wait_until</span> <span class='lbrace'>{</span> <span class='const'>BasePage</span><span class='period'>.</span><span class='id identifier rubyid_new'>new</span><span class='lparen'>(</span><span class='gvar'>$browser</span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_success_alert'>success_alert</span><span class='period'>.</span><span class='id identifier rubyid_present?'>present?</span> <span class='rbrace'>}</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
  </div>


<h1>Class: LoginHelper
  
  
  
</h1>

<dl class="box">
  
    <dt class="r1">Inherits:</dt>
    <dd class="r1">
      <span class="inheritName">Object</span>
      
        <ul class="fullTree">
          <li>Object</li>
          
            <li class="next">LoginHelper</li>
          
        </ul>
        <a href="#" class="inheritanceTree">show all</a>
      
      </dd>
    
  
  
    
  
    
  
  
  
    <dt class="r2 last">Defined in:</dt>
    <dd class="r2 last">helpers/login_helper.rb</dd>
  
</dl>
<div class="clear"></div>

<h2>Overview</h2><div class="docstring">
  <div class="discussion">
    
<p>Login helper</p>


  </div>
</div>
<div class="tags">
  

</div>






  
    <h2>
      Class Method Summary
      <small>(<a href="#" class="summary_toggle">collapse</a>)</small>
    </h2>

    <ul class="summary">
      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#login-class_method" title="login (class method)">+ (Object) <strong>login</strong>(username, password) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Logs in with a given username and password.</p>
</div></span>
  
</li>

      
    </ul>
  



  <div id="class_method_details" class="method_details_list">
    <h2>Class Method Details</h2>

    
      <div class="method_details first">
  <h3 class="signature first" id="login-class_method">
  
    + (<tt>Object</tt>) <strong>login</strong>(username, password) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Logs in with a given username and password</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>username</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
    </li>
  
    <li>
      
        <span class='name'>password</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


8
9
10
11
12
13</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'helpers/login_helper.rb', line 8</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_login'>login</span><span class='lparen'>(</span><span class='id identifier rubyid_username'>username</span><span class='comma'>,</span> <span class='id identifier rubyid_password'>password</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_login_page'>login_page</span> <span class='op'>=</span> <span class='const'>LoginPage</span><span class='period'>.</span><span class='id identifier rubyid_new'>new</span> <span class='gvar'>$browser</span>
  <span class='id identifier rubyid_login_page'>login_page</span><span class='period'>.</span><span class='id identifier rubyid_username'>username</span><span class='period'>.</span><span class='id identifier rubyid_set'>set</span> <span class='id identifier rubyid_username'>username</span>
  <span class='id identifier rubyid_login_page'>login_page</span><span class='period'>.</span><span class='id identifier rubyid_password'>password</span><span class='period'>.</span><span class='id identifier rubyid_set'>set</span> <span class='id identifier rubyid_password'>password</span>
  <span class='id identifier rubyid_login_page'>login_page</span><span class='period'>.</span><span class='id identifier rubyid_login'>login</span><span class='period'>.</span><span class='id identifier rubyid_click'>click</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
  </div>


<h1>Class: RosterPlayerPage
  
  
  
</h1>

<dl class="box">
  
    <dt class="r1">Inherits:</dt>
    <dd class="r1">
      <span class="inheritName"><span class='object_link'><a href="" title="BasePage (class)">BasePage</a></span></span>
      
        <ul class="fullTree">
          <li>Object</li>
          
            <li class="next"><span class='object_link'><a href="" title="BasePage (class)">BasePage</a></span></li>
          
            <li class="next">RosterPlayerPage</li>
          
        </ul>
        <a href="#" class="inheritanceTree">show all</a>
      
      </dd>
    
  
  
    
  
    
  
  
  
    <dt class="r2 last">Defined in:</dt>
    <dd class="r2 last">pages/roster_player_page.rb</dd>
  
</dl>
<div class="clear"></div>

<h2>Overview</h2><div class="docstring">
  <div class="discussion">
    
<p>Roster Player Page</p>


  </div>
</div>
<div class="tags">
  

</div>






  
    <h2>
      Class Method Summary
      <small>(<a href="#" class="summary_toggle">collapse</a>)</small>
    </h2>

    <ul class="summary">
      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#add_players_modal-class_method" title="add_players_modal (class method)">+ (Object) <strong>add_players_modal</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each add_players_modal() defined in the page object these methods are
added: *  - Returns the add_players_modal.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#player_table-class_method" title="player_table (class method)">+ (Object) <strong>player_table</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each player_table() defined in the page object these methods are added:
*  - Returns the player_table.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#remove_players_modal-class_method" title="remove_players_modal (class method)">+ (Object) <strong>remove_players_modal</strong>(element_name, selector) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>For each remove_players_modal() defined in the page object these methods
are added: *  - Returns the remove_player_modal.</p>
</div></span>
  
</li>

      
    </ul>
  


  
  
  
  
  
  
  
  
  <h3 class="inherited">Methods inherited from <span class='object_link'><a href="" title="BasePage (class)">BasePage</a></span></h3>
  <p class="inherited"><span class='object_link'><a href="#area-class_method" title="BasePage.area (method)">area</a></span>, <span class='object_link'><a href="#areas-class_method" title="BasePage.areas (method)">areas</a></span>, <span class='object_link'><a href="#button-class_method" title="BasePage.button (method)">button</a></span>, <span class='object_link'><a href="#buttons-class_method" title="BasePage.buttons (method)">buttons</a></span>, <span class='object_link'><a href="#checkbox-class_method" title="BasePage.checkbox (method)">checkbox</a></span>, <span class='object_link'><a href="#checkboxes-class_method" title="BasePage.checkboxes (method)">checkboxes</a></span>, <span class='object_link'><a href="#div-class_method" title="BasePage.div (method)">div</a></span>, <span class='object_link'><a href="#divs-class_method" title="BasePage.divs (method)">divs</a></span>, <span class='object_link'><a href="#dlist-class_method" title="BasePage.dlist (method)">dlist</a></span>, <span class='object_link'><a href="#dlists-class_method" title="BasePage.dlists (method)">dlists</a></span>, <span class='object_link'><a href="#dropdown-class_method" title="BasePage.dropdown (method)">dropdown</a></span>, <span class='object_link'><a href="#dropdowns-class_method" title="BasePage.dropdowns (method)">dropdowns</a></span>, <span class='object_link'><a href="#element-class_method" title="BasePage.element (method)">element</a></span>, <span class='object_link'><a href="#elements-class_method" title="BasePage.elements (method)">elements</a></span>, <span class='object_link'><a href="#expected_element-class_method" title="BasePage.expected_element (method)">expected_element</a></span>, <span class='object_link'><a href="#file_field-class_method" title="BasePage.file_field (method)">file_field</a></span>, <span class='object_link'><a href="#file_fields-class_method" title="BasePage.file_fields (method)">file_fields</a></span>, <span class='object_link'><a href="#font-class_method" title="BasePage.font (method)">font</a></span>, <span class='object_link'><a href="#fonts-class_method" title="BasePage.fonts (method)">fonts</a></span>, <span class='object_link'><a href="#form-class_method" title="BasePage.form (method)">form</a></span>, <span class='object_link'><a href="#forms-class_method" title="BasePage.forms (method)">forms</a></span>, <span class='object_link'><a href="#h1-class_method" title="BasePage.h1 (method)">h1</a></span>, <span class='object_link'><a href="#h1s-class_method" title="BasePage.h1s (method)">h1s</a></span>, <span class='object_link'><a href="#h2-class_method" title="BasePage.h2 (method)">h2</a></span>, <span class='object_link'><a href="#h2s-class_method" title="BasePage.h2s (method)">h2s</a></span>, <span class='object_link'><a href="#h3-class_method" title="BasePage.h3 (method)">h3</a></span>, <span class='object_link'><a href="#h3s-class_method" title="BasePage.h3s (method)">h3s</a></span>, <span class='object_link'><a href="#h4-class_method" title="BasePage.h4 (method)">h4</a></span>, <span class='object_link'><a href="#h4s-class_method" title="BasePage.h4s (method)">h4s</a></span>, <span class='object_link'><a href="#h5-class_method" title="BasePage.h5 (method)">h5</a></span>, <span class='object_link'><a href="#h5s-class_method" title="BasePage.h5s (method)">h5s</a></span>, <span class='object_link'><a href="#h7-class_method" title="BasePage.h7 (method)">h7</a></span>, <span class='object_link'><a href="#h7s-class_method" title="BasePage.h7s (method)">h7s</a></span>, <span class='object_link'><a href="#hidden-class_method" title="BasePage.hidden (method)">hidden</a></span>, <span class='object_link'><a href="#hiddens-class_method" title="BasePage.hiddens (method)">hiddens</a></span>, <span class='object_link'><a href="#iframe-class_method" title="BasePage.iframe (method)">iframe</a></span>, <span class='object_link'><a href="#iframes-class_method" title="BasePage.iframes (method)">iframes</a></span>, <span class='object_link'><a href="#image-class_method" title="BasePage.image (method)">image</a></span>, <span class='object_link'><a href="#images-class_method" title="BasePage.images (method)">images</a></span>, <span class='object_link'><a href="#initialize-instance_method" title="BasePage#initialize (method)">#initialize</a></span>, <span class='object_link'><a href="#input-class_method" title="BasePage.input (method)">input</a></span>, <span class='object_link'><a href="#inputs-class_method" title="BasePage.inputs (method)">inputs</a></span>, <span class='object_link'><a href="#li-class_method" title="BasePage.li (method)">li</a></span>, <span class='object_link'><a href="#link-class_method" title="BasePage.link (method)">link</a></span>, <span class='object_link'><a href="#links-class_method" title="BasePage.links (method)">links</a></span>, <span class='object_link'><a href="#lis-class_method" title="BasePage.lis (method)">lis</a></span>, <span class='object_link'><a href="#method_missing-instance_method" title="BasePage#method_missing (method)">#method_missing</a></span>, <span class='object_link'><a href="#option-class_method" title="BasePage.option (method)">option</a></span>, <span class='object_link'><a href="#options-class_method" title="BasePage.options (method)">options</a></span>, <span class='object_link'><a href="#page_url-class_method" title="BasePage.page_url (method)">page_url</a></span>, <span class='object_link'><a href="#radio-class_method" title="BasePage.radio (method)">radio</a></span>, <span class='object_link'><a href="#radios-class_method" title="BasePage.radios (method)">radios</a></span>, <span class='object_link'><a href="#select-class_method" title="BasePage.select (method)">select</a></span>, <span class='object_link'><a href="#selects-class_method" title="BasePage.selects (method)">selects</a></span>, <span class='object_link'><a href="#span-class_method" title="BasePage.span (method)">span</a></span>, <span class='object_link'><a href="#spans-class_method" title="BasePage.spans (method)">spans</a></span>, <span class='object_link'><a href="#table-class_method" title="BasePage.table (method)">table</a></span>, <span class='object_link'><a href="#table_cell-class_method" title="BasePage.table_cell (method)">table_cell</a></span>, <span class='object_link'><a href="#table_cells-class_method" title="BasePage.table_cells (method)">table_cells</a></span>, <span class='object_link'><a href="#table_section-class_method" title="BasePage.table_section (method)">table_section</a></span>, <span class='object_link'><a href="#table_sections-class_method" title="BasePage.table_sections (method)">table_sections</a></span>, <span class='object_link'><a href="#tables-class_method" title="BasePage.tables (method)">tables</a></span>, <span class='object_link'><a href="#td-class_method" title="BasePage.td (method)">td</a></span>, <span class='object_link'><a href="#tds-class_method" title="BasePage.tds (method)">tds</a></span>, <span class='object_link'><a href="#text_area-class_method" title="BasePage.text_area (method)">text_area</a></span>, <span class='object_link'><a href="#text_areas-class_method" title="BasePage.text_areas (method)">text_areas</a></span>, <span class='object_link'><a href="#text_field-class_method" title="BasePage.text_field (method)">text_field</a></span>, <span class='object_link'><a href="#text_fields-class_method" title="BasePage.text_fields (method)">text_fields</a></span>, <span class='object_link'><a href="#title-class_method" title="BasePage.title (method)">title</a></span>, <span class='object_link'><a href="#tr-class_method" title="BasePage.tr (method)">tr</a></span>, <span class='object_link'><a href="#trs-class_method" title="BasePage.trs (method)">trs</a></span>, <span class='object_link'><a href="#ul-class_method" title="BasePage.ul (method)">ul</a></span>, <span class='object_link'><a href="#uls-class_method" title="BasePage.uls (method)">uls</a></span></p>
<div id="constructor_details" class="method_details_list">
  <h2>Constructor Details</h2>
  
    <p class="notice">This class inherits a constructor from <span class='object_link'><a href="#initialize-instance_method" title="BasePage#initialize (method)">BasePage</a></span></p>
  
</div>
<div id="method_missing_details" class="method_details_list">
  <h2>Dynamic Method Handling</h2>
  <p class="notice super">
    This class handles dynamic methods through the <tt>method_missing</tt> method
    
      in the class <span class='object_link'><a href="#method_missing-instance_method" title="BasePage#method_missing (method)">BasePage</a></span>
    
  </p>
  
</div>


  <div id="class_method_details" class="method_details_list">
    <h2>Class Method Details</h2>

    
      <div class="method_details first">
  <h3 class="signature first" id="add_players_modal-class_method">
  
    + (<tt>Object</tt>) <strong>add_players_modal</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each add_players_modal() defined in the page object these methods are
added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the add_players_modal</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new add_players_modal.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector of the select element the selector is designed around.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


27
28
29
30
31</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/roster_player_page.rb', line 27</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_add_players_modal'>add_players_modal</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='const'>AddPlayersModal</span><span class='period'>.</span><span class='id identifier rubyid_new'>new</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="player_table-class_method">
  
    + (<tt>Object</tt>) <strong>player_table</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each player_table() defined in the page object these methods are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the player_table</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new player_table.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector of the select element the selector is designed around.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


17
18
19
20
21</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/roster_player_page.rb', line 17</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_player_table'>player_table</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='const'>PlayerTableComponent</span><span class='period'>.</span><span class='id identifier rubyid_new'>new</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="remove_players_modal-class_method">
  
    + (<tt>Object</tt>) <strong>remove_players_modal</strong>(element_name, selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>For each remove_players_modal() defined in the page object these methods
are added:</p>
<ul><li>
<p>&lt;name&gt; - Returns the remove_player_modal</p>
</li></ul>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>element_name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The desired name for the new remove_players_modal.</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>selector</span>
      
      
        <span class='type'>(<tt>Hash</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The selector of the select element the selector is designed around.</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


37
38
39
40
41</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'pages/roster_player_page.rb', line 37</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_remove_players_modal'>remove_players_modal</span><span class='lparen'>(</span><span class='id identifier rubyid_element_name'>element_name</span><span class='comma'>,</span> <span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_define_method'>define_method</span> <span class='id identifier rubyid_element_name'>element_name</span><span class='period'>.</span><span class='id identifier rubyid_to_s'>to_s</span> <span class='kw'>do</span>
    <span class='const'>RemovePlayersModal</span><span class='period'>.</span><span class='id identifier rubyid_new'>new</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
  </div>


<h1>Class: AddPlayersModal
  
  
  
</h1>

<dl class="box">
  
    <dt class="r1">Inherits:</dt>
    <dd class="r1">
      <span class="inheritName"><span class='object_link'><a href="" title="BaseModal (class)">BaseModal</a></span></span>
      
        <ul class="fullTree">
          <li>Object</li>
          
            <li class="next"><span class='object_link'><a href="" title="BaseModal (class)">BaseModal</a></span></li>
          
            <li class="next">AddPlayersModal</li>
          
        </ul>
        <a href="#" class="inheritanceTree">show all</a>
      
      </dd>
    
  
  
    
  
    
  
  
  
    <dt class="r2 last">Defined in:</dt>
    <dd class="r2 last">modals/add_players_modal.rb</dd>
  
</dl>
<div class="clear"></div>

<h2>Overview</h2><div class="docstring">
  <div class="discussion">
    
<p>Object representing the Add Players modal in roster</p>


  </div>
</div>
<div class="tags">
  

</div>






  
    <h2>
      Instance Method Summary
      <small>(<a href="#" class="summary_toggle">collapse</a>)</small>
    </h2>

    <ul class="summary">
      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#add_players-instance_method" title="#add_players (instance method)">- (Object) <strong>add_players</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Clicks the &#39;Add Players&#39; button.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#cancel-instance_method" title="#cancel (instance method)">- (Object) <strong>cancel</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Clicks the &#39;Cancel&#39; button.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#insert_player-instance_method" title="#insert_player (instance method)">- (Object) <strong>insert_player</strong>(name, email) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Inserts a player in the first available form.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#remove_player-instance_method" title="#remove_player (instance method)">- (Object) <strong>remove_player</strong>(name) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Remove a player by a given name.</p>
</div></span>
  
</li>

      
    </ul>
  


  
  
  
  
  
  
  
  
  <h3 class="inherited">Methods inherited from <span class='object_link'><a href="" title="BaseModal (class)">BaseModal</a></span></h3>
  <p class="inherited"><span class='object_link'><a href="#exist%3F-instance_method" title="BaseModal#exist? (method)">#exist?</a></span>, <span class='object_link'><a href="#exit-instance_method" title="BaseModal#exit (method)">#exit</a></span>, <span class='object_link'><a href="#initialize-instance_method" title="BaseModal#initialize (method)">#initialize</a></span>, <span class='object_link'><a href="#present%3F-instance_method" title="BaseModal#present? (method)">#present?</a></span>, <span class='object_link'><a href="#visible%3F-instance_method" title="BaseModal#visible? (method)">#visible?</a></span></p>
<div id="constructor_details" class="method_details_list">
  <h2>Constructor Details</h2>
  
    <p class="notice">This class inherits a constructor from <span class='object_link'><a href="#initialize-instance_method" title="BaseModal#initialize (method)">BaseModal</a></span></p>
  
</div>


  <div id="instance_method_details" class="method_details_list">
    <h2>Instance Method Details</h2>

    
      <div class="method_details first">
  <h3 class="signature first" id="add_players-instance_method">
  
    - (<tt>Object</tt>) <strong>add_players</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Clicks the &#39;Add Players&#39; button</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


12
13
14</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'modals/add_players_modal.rb', line 12</span>

<span class='kw'>def</span> <span class='id identifier rubyid_add_players'>add_players</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_button'>button</span><span class='lparen'>(</span><span class='label'>css:</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>footer button:nth-child(2)</span><span class='tstring_end'>&#39;</span></span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_click'>click</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="cancel-instance_method">
  
    - (<tt>Object</tt>) <strong>cancel</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Clicks the &#39;Cancel&#39; button</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


7
8
9</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'modals/add_players_modal.rb', line 7</span>

<span class='kw'>def</span> <span class='id identifier rubyid_cancel'>cancel</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_button'>button</span><span class='lparen'>(</span><span class='label'>css:</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>footer button:nth-child(1)</span><span class='tstring_end'>&#39;</span></span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_click'>click</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="insert_player-instance_method">
  
    - (<tt>Object</tt>) <strong>insert_player</strong>(name, email) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Inserts a player in the first available form</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The player&#39;s name</p>
</div>
      
    </li>
  
    <li>
      
        <span class='name'>email</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The player&#39;s email</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


19
20
21
22
23</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'modals/add_players_modal.rb', line 19</span>

<span class='kw'>def</span> <span class='id identifier rubyid_insert_player'>insert_player</span><span class='lparen'>(</span><span class='id identifier rubyid_name'>name</span><span class='comma'>,</span> <span class='id identifier rubyid_email'>email</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_row'>row</span> <span class='op'>=</span> <span class='id identifier rubyid_first_available_player_form'>first_available_player_form</span>
  <span class='id identifier rubyid_row'>row</span><span class='period'>.</span><span class='id identifier rubyid_name'>name</span> <span class='op'>=</span> <span class='id identifier rubyid_name'>name</span>
  <span class='id identifier rubyid_row'>row</span><span class='period'>.</span><span class='id identifier rubyid_email'>email</span> <span class='op'>=</span> <span class='id identifier rubyid_email'>email</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="remove_player-instance_method">
  
    - (<tt>Object</tt>) <strong>remove_player</strong>(name) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Remove a player by a given name</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The player&#39;s name</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


27
28
29</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'modals/add_players_modal.rb', line 27</span>

<span class='kw'>def</span> <span class='id identifier rubyid_remove_player'>remove_player</span><span class='lparen'>(</span><span class='id identifier rubyid_name'>name</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_find_row_by_name'>find_row_by_name</span><span class='lparen'>(</span><span class='id identifier rubyid_name'>name</span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_remove'>remove</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
  </div>


<h1>Class: BaseComponent
  
  
  
</h1>

<dl class="box">
  
    <dt class="r1">Inherits:</dt>
    <dd class="r1">
      <span class="inheritName">Object</span>
      
        <ul class="fullTree">
          <li>Object</li>
          
            <li class="next">BaseComponent</li>
          
        </ul>
        <a href="#" class="inheritanceTree">show all</a>
      
      </dd>
    
  
  
    
  
    
  
  
  
    <dt class="r2 last">Defined in:</dt>
    <dd class="r2 last">components/base_component.rb</dd>
  
</dl>
<div class="clear"></div>

<h2>Overview</h2><div class="docstring">
  <div class="discussion">
    
<p>Base object for all components</p>


  </div>
</div>
<div class="tags">
  

</div><div id="subclasses">
  <h2>Direct Known Subclasses</h2>
  <p class="children"><span class='object_link'><a href="" title="AddPlayerRowComponent (class)">AddPlayerRowComponent</a></span>, <span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span>, <span class='object_link'><a href="" title="PlayerTableComponent (class)">PlayerTableComponent</a></span></p>
</div>







  
    <h2>
      Instance Method Summary
      <small>(<a href="#" class="summary_toggle">collapse</a>)</small>
    </h2>

    <ul class="summary">
      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#exist%3F-instance_method" title="#exist? (instance method)">- (Boolean) <strong>exist?</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Does the component exist?.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#initialize-instance_method" title="#initialize (instance method)">- (BaseComponent) <strong>initialize</strong>(selector) </a>
    

    
  </span>
  
  
    <span class="note title constructor">constructor</span>
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Initializes the component.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#present%3F-instance_method" title="#present? (instance method)">- (Boolean) <strong>present?</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Is the component present?.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#visible%3F-instance_method" title="#visible? (instance method)">- (Boolean) <strong>visible?</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Is the component visible?.</p>
</div></span>
  
</li>

      
    </ul>
  

<div id="constructor_details" class="method_details_list">
  <h2>Constructor Details</h2>
  
    <div class="method_details first">
  <h3 class="signature first" id="initialize-instance_method">
  
    - (<tt><span class='object_link'><a href="" title="BaseComponent (class)">BaseComponent</a></span></tt>) <strong>initialize</strong>(selector) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Initializes the component</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


4
5
6</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/base_component.rb', line 4</span>

<span class='kw'>def</span> <span class='id identifier rubyid_initialize'>initialize</span><span class='lparen'>(</span><span class='id identifier rubyid_selector'>selector</span><span class='rparen'>)</span>
  <span class='ivar'>@selector</span> <span class='op'>=</span> <span class='id identifier rubyid_selector'>selector</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
  
</div>


  <div id="instance_method_details" class="method_details_list">
    <h2>Instance Method Details</h2>

    
      <div class="method_details first">
  <h3 class="signature first" id="exist?-instance_method">
  
    - (<tt>Boolean</tt>) <strong>exist?</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Does the component exist?</p>


  </div>
</div>
<div class="tags">
  
<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>Boolean</tt>)</span>
      
      
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


22
23
24</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/base_component.rb', line 22</span>

<span class='kw'>def</span> <span class='id identifier rubyid_exist?'>exist?</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_exist?'>exist?</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="present?-instance_method">
  
    - (<tt>Boolean</tt>) <strong>present?</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Is the component present?</p>


  </div>
</div>
<div class="tags">
  
<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>Boolean</tt>)</span>
      
      
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


10
11
12</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/base_component.rb', line 10</span>

<span class='kw'>def</span> <span class='id identifier rubyid_present?'>present?</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_present?'>present?</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="visible?-instance_method">
  
    - (<tt>Boolean</tt>) <strong>visible?</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Is the component visible?</p>


  </div>
</div>
<div class="tags">
  
<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>Boolean</tt>)</span>
      
      
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


16
17
18</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/base_component.rb', line 16</span>

<span class='kw'>def</span> <span class='id identifier rubyid_visible?'>visible?</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_when_present'>when_present</span><span class='period'>.</span><span class='id identifier rubyid_visible?'>visible?</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
  </div>


<h1>Class: RemovePlayersModal
  
  
  
</h1>

<dl class="box">
  
    <dt class="r1">Inherits:</dt>
    <dd class="r1">
      <span class="inheritName"><span class='object_link'><a href="" title="BaseModal (class)">BaseModal</a></span></span>
      
        <ul class="fullTree">
          <li>Object</li>
          
            <li class="next"><span class='object_link'><a href="" title="BaseModal (class)">BaseModal</a></span></li>
          
            <li class="next">RemovePlayersModal</li>
          
        </ul>
        <a href="#" class="inheritanceTree">show all</a>
      
      </dd>
    
  
  
    
  
    
  
  
  
    <dt class="r2 last">Defined in:</dt>
    <dd class="r2 last">modals/remove_players_modal.rb</dd>
  
</dl>
<div class="clear"></div>

<h2>Overview</h2><div class="docstring">
  <div class="discussion">
    
<p>Object representing Remove Players Modal</p>


  </div>
</div>
<div class="tags">
  

</div>






  
    <h2>
      Instance Method Summary
      <small>(<a href="#" class="summary_toggle">collapse</a>)</small>
    </h2>

    <ul class="summary">
      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#cancel-instance_method" title="#cancel (instance method)">- (Object) <strong>cancel</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Clicks &#39;Cancel&#39; on the modal.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#remove_players-instance_method" title="#remove_players (instance method)">- (Object) <strong>remove_players</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Clicks &#39;Remove Players&#39; on the modal.</p>
</div></span>
  
</li>

      
    </ul>
  


  
  
  
  
  
  
  
  
  <h3 class="inherited">Methods inherited from <span class='object_link'><a href="" title="BaseModal (class)">BaseModal</a></span></h3>
  <p class="inherited"><span class='object_link'><a href="#exist%3F-instance_method" title="BaseModal#exist? (method)">#exist?</a></span>, <span class='object_link'><a href="#exit-instance_method" title="BaseModal#exit (method)">#exit</a></span>, <span class='object_link'><a href="#initialize-instance_method" title="BaseModal#initialize (method)">#initialize</a></span>, <span class='object_link'><a href="#present%3F-instance_method" title="BaseModal#present? (method)">#present?</a></span>, <span class='object_link'><a href="#visible%3F-instance_method" title="BaseModal#visible? (method)">#visible?</a></span></p>
<div id="constructor_details" class="method_details_list">
  <h2>Constructor Details</h2>
  
    <p class="notice">This class inherits a constructor from <span class='object_link'><a href="#initialize-instance_method" title="BaseModal#initialize (method)">BaseModal</a></span></p>
  
</div>


  <div id="instance_method_details" class="method_details_list">
    <h2>Instance Method Details</h2>

    
      <div class="method_details first">
  <h3 class="signature first" id="cancel-instance_method">
  
    - (<tt>Object</tt>) <strong>cancel</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Clicks &#39;Cancel&#39; on the modal</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


6
7
8</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'modals/remove_players_modal.rb', line 6</span>

<span class='kw'>def</span> <span class='id identifier rubyid_cancel'>cancel</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_button'>button</span><span class='lparen'>(</span><span class='label'>css:</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>footer button</span><span class='tstring_end'>&#39;</span></span><span class='comma'>,</span> <span class='label'>index:</span> <span class='int'>0</span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_click'>click</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="remove_players-instance_method">
  
    - (<tt>Object</tt>) <strong>remove_players</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Clicks &#39;Remove Players&#39; on the modal</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


11
12
13</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'modals/remove_players_modal.rb', line 11</span>

<span class='kw'>def</span> <span class='id identifier rubyid_remove_players'>remove_players</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_button'>button</span><span class='lparen'>(</span><span class='label'>css:</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>footer button</span><span class='tstring_end'>&#39;</span></span><span class='comma'>,</span> <span class='label'>index:</span> <span class='int'>1</span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_click'>click</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
  </div>


<h1>Class: RosterPlayerHelper
  
  
  
</h1>

<dl class="box">
  
    <dt class="r1">Inherits:</dt>
    <dd class="r1">
      <span class="inheritName"><span class='object_link'><a href="" title="BaseHelper (class)">BaseHelper</a></span></span>
      
        <ul class="fullTree">
          <li>Object</li>
          
            <li class="next"><span class='object_link'><a href="" title="BaseHelper (class)">BaseHelper</a></span></li>
          
            <li class="next">RosterPlayerHelper</li>
          
        </ul>
        <a href="#" class="inheritanceTree">show all</a>
      
      </dd>
    
  
  
    
  
    
  
  
  
    <dt class="r2 last">Defined in:</dt>
    <dd class="r2 last">helpers/roster_player_helper.rb</dd>
  
</dl>
<div class="clear"></div>

<h2>Overview</h2><div class="docstring">
  <div class="discussion">
    
<p>Helper class for Roster Player Page</p>


  </div>
</div>
<div class="tags">
  

</div>






  
    <h2>
      Class Method Summary
      <small>(<a href="#" class="summary_toggle">collapse</a>)</small>
    </h2>

    <ul class="summary">
      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#add_players-class_method" title="add_players (class method)">+ (Object) <strong>add_players</strong>(players) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Adds players from the roster player page.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#get_table_size-class_method" title="get_table_size (class method)">+ (Fixnum) <strong>get_table_size</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Returns the number of rows in the table.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#remove_players-class_method" title="remove_players (class method)">+ (Object) <strong>remove_players</strong>(players) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Removes players from the Roster Player table.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#search-class_method" title="search (class method)">+ (Object) <strong>search</strong>(input) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Inserts text into the search text field.</p>
</div></span>
  
</li>

      
    </ul>
  


  
  
  
  
  
  
  
  
  <h3 class="inherited">Methods inherited from <span class='object_link'><a href="" title="BaseHelper (class)">BaseHelper</a></span></h3>
  <p class="inherited"><span class='object_link'><a href="#wait_for_success_alert_to_be_present-class_method" title="BaseHelper.wait_for_success_alert_to_be_present (method)">wait_for_success_alert_to_be_present</a></span></p>


  <div id="class_method_details" class="method_details_list">
    <h2>Class Method Details</h2>

    
      <div class="method_details first">
  <h3 class="signature first" id="add_players-class_method">
  
    + (<tt>Object</tt>) <strong>add_players</strong>(players) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Adds players from the roster player page</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>players</span>
      
      
        <span class='type'>(<tt>Hash | Array&lt;Hash&gt;</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The players to add</p>
</div>
      
    </li>
  
</ul>

  
    
    
    <p class="tag_title">Options Hash (<tt>players</tt>):</p>
    <ul class="option">
      
        <li>
          <span class="name">:name</span>
          <span class="type">(<tt>String</tt>)</span>
          <span class="default">
            
          </span>
          
        </li>
      
        <li>
          <span class="name">:email</span>
          <span class="type">(<tt>String</tt>)</span>
          <span class="default">
            
          </span>
          
        </li>
      
    </ul>
  


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


10
11
12
13
14
15
16
17
18
19
20
21
22</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'helpers/roster_player_helper.rb', line 10</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_add_players'>add_players</span><span class='lparen'>(</span><span class='id identifier rubyid_players'>players</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_players'>players</span> <span class='op'>=</span> <span class='lbracket'>[</span><span class='id identifier rubyid_players'>players</span><span class='rbracket'>]</span> <span class='kw'>if</span> <span class='id identifier rubyid_players'>players</span><span class='period'>.</span><span class='id identifier rubyid_class'>class</span> <span class='op'>==</span> <span class='const'>Hash</span>

  <span class='id identifier rubyid_page'>page</span> <span class='op'>=</span> <span class='const'>RosterPlayerPage</span><span class='period'>.</span><span class='id identifier rubyid_new'>new</span> <span class='gvar'>$browser</span>
  <span class='id identifier rubyid_page'>page</span><span class='period'>.</span><span class='id identifier rubyid_add_players'>add_players</span><span class='period'>.</span><span class='id identifier rubyid_click'>click</span>

  <span class='id identifier rubyid_players'>players</span><span class='period'>.</span><span class='id identifier rubyid_each'>each</span> <span class='kw'>do</span> <span class='op'>|</span><span class='id identifier rubyid_player'>player</span><span class='op'>|</span>
    <span class='id identifier rubyid_page'>page</span><span class='period'>.</span><span class='id identifier rubyid_add_players_modal'>add_players_modal</span><span class='period'>.</span><span class='id identifier rubyid_insert_player'>insert_player</span> <span class='id identifier rubyid_player'>player</span><span class='lbracket'>[</span><span class='symbol'>:name</span><span class='rbracket'>]</span><span class='comma'>,</span> <span class='id identifier rubyid_player'>player</span><span class='lbracket'>[</span><span class='symbol'>:email</span><span class='rbracket'>]</span>
  <span class='kw'>end</span>

  <span class='id identifier rubyid_page'>page</span><span class='period'>.</span><span class='id identifier rubyid_add_players_modal'>add_players_modal</span><span class='period'>.</span><span class='id identifier rubyid_add_players'>add_players</span>
  <span class='gvar'>$browser</span><span class='period'>.</span><span class='id identifier rubyid_wait_until'>wait_until</span> <span class='lbrace'>{</span> <span class='const'>RosterPlayerPage</span><span class='period'>.</span><span class='id identifier rubyid_new'>new</span><span class='lparen'>(</span><span class='gvar'>$browser</span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_success_alert'>success_alert</span><span class='period'>.</span><span class='id identifier rubyid_present?'>present?</span> <span class='rbrace'>}</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="get_table_size-class_method">
  
    + (<tt>Fixnum</tt>) <strong>get_table_size</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns the number of rows in the table</p>


  </div>
</div>
<div class="tags">
  
<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>Fixnum</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The table size</p>
</div>
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


26
27
28</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'helpers/roster_player_helper.rb', line 26</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_get_table_size'>get_table_size</span>
  <span class='const'>RosterPlayerPage</span><span class='period'>.</span><span class='id identifier rubyid_new'>new</span><span class='lparen'>(</span><span class='gvar'>$browser</span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_players_table'>players_table</span><span class='period'>.</span><span class='id identifier rubyid_size'>size</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="remove_players-class_method">
  
    + (<tt>Object</tt>) <strong>remove_players</strong>(players) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Removes players from the Roster Player table</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>players</span>
      
      
        <span class='type'>(<tt>String | Array&lt;String&gt;</tt>)</span>
      
      
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


32
33
34
35
36
37
38
39
40
41
42</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'helpers/roster_player_helper.rb', line 32</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_remove_players'>remove_players</span><span class='lparen'>(</span><span class='id identifier rubyid_players'>players</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_page'>page</span> <span class='op'>=</span> <span class='const'>RosterPlayerPage</span><span class='period'>.</span><span class='id identifier rubyid_new'>new</span> <span class='gvar'>$browser</span>

  <span class='id identifier rubyid_players'>players</span> <span class='op'>=</span> <span class='lbracket'>[</span><span class='id identifier rubyid_players'>players</span><span class='rbracket'>]</span> <span class='kw'>unless</span> <span class='id identifier rubyid_players'>players</span><span class='period'>.</span><span class='id identifier rubyid_class'>class</span> <span class='op'>==</span> <span class='const'>Array</span>
  <span class='id identifier rubyid_players'>players</span><span class='period'>.</span><span class='id identifier rubyid_each'>each</span> <span class='kw'>do</span> <span class='op'>|</span><span class='id identifier rubyid_player'>player</span><span class='op'>|</span>
    <span class='id identifier rubyid_page'>page</span><span class='period'>.</span><span class='id identifier rubyid_players_table'>players_table</span><span class='period'>.</span><span class='id identifier rubyid_get_first_row_by_name'>get_first_row_by_name</span><span class='lparen'>(</span><span class='id identifier rubyid_player'>player</span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_check'>check</span>
  <span class='kw'>end</span>

  <span class='id identifier rubyid_page'>page</span><span class='period'>.</span><span class='id identifier rubyid_remove_players'>remove_players</span><span class='period'>.</span><span class='id identifier rubyid_click'>click</span>
  <span class='id identifier rubyid_page'>page</span><span class='period'>.</span><span class='id identifier rubyid_remove_players_modal'>remove_players_modal</span><span class='period'>.</span><span class='id identifier rubyid_remove_players'>remove_players</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="search-class_method">
  
    + (<tt>Object</tt>) <strong>search</strong>(input) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Inserts text into the search text field</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>input</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The text to search for</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


46
47
48
49</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'helpers/roster_player_helper.rb', line 46</span>

<span class='kw'>def</span> <span class='kw'>self</span><span class='period'>.</span><span class='id identifier rubyid_search'>search</span><span class='lparen'>(</span><span class='id identifier rubyid_input'>input</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_page'>page</span> <span class='op'>=</span> <span class='const'>RosterPlayerPage</span><span class='period'>.</span><span class='id identifier rubyid_new'>new</span> <span class='gvar'>$browser</span>
  <span class='id identifier rubyid_page'>page</span><span class='period'>.</span><span class='id identifier rubyid_search'>search</span><span class='period'>.</span><span class='id identifier rubyid_set'>set</span> <span class='id identifier rubyid_input'>input</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
  </div>


<h1>Class: PlayerRowComponent
  
  
  
</h1>

<dl class="box">
  
    <dt class="r1">Inherits:</dt>
    <dd class="r1">
      <span class="inheritName"><span class='object_link'><a href="" title="BaseComponent (class)">BaseComponent</a></span></span>
      
        <ul class="fullTree">
          <li>Object</li>
          
            <li class="next"><span class='object_link'><a href="" title="BaseComponent (class)">BaseComponent</a></span></li>
          
            <li class="next">PlayerRowComponent</li>
          
        </ul>
        <a href="#" class="inheritanceTree">show all</a>
      
      </dd>
    
  
  
    
  
    
  
  
  
    <dt class="r2 last">Defined in:</dt>
    <dd class="r2 last">components/player_row_component.rb</dd>
  
</dl>
<div class="clear"></div>

<h2>Overview</h2><div class="docstring">
  <div class="discussion">
    
  <div class="note notetag">
    <strong>Note:</strong>
    <div class='inline'>
<p>This should be used within the context of the player table.
<span class='object_link'><a href="" title="PlayerTableComponent (class)">PlayerTableComponent</a></span></p>
</div>
  </div>


<p>Class representing a player row.</p>


  </div>
</div>
<div class="tags">
  
  <div class="examples">
    <p class="tag_title">Examples:</p>
    
      
        <p class="example_title"><div class='inline'>
<p>Element Definition</p>
</div></p>
      
      <pre class="example code"><code><span class='lbrace'>{</span><span class='label'>css:</span> <span class='id identifier rubyid_tbody'>tbody</span> <span class='op'>&gt;</span> <span class='id identifier rubyid_tr'>tr</span><span class='rbrace'>}</span></code></pre>
    
  </div>


</div>






  
    <h2>
      Instance Method Summary
      <small>(<a href="#" class="summary_toggle">collapse</a>)</small>
    </h2>

    <ul class="summary">
      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#change_status-instance_method" title="#change_status (instance method)">- (Object) <strong>change_status</strong>(status) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Changes the status of a player.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#check-instance_method" title="#check (instance method)">- (Object) <strong>check</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Checks the select checkbox.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#name-instance_method" title="#name (instance method)">- (String) <strong>name</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Returns the name of a player.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#number-instance_method" title="#number (instance method)">- (String) <strong>number</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Returns the status of a number.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#positions-instance_method" title="#positions (instance method)">- (String) <strong>positions</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Returns the position(s) of a player.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#status-instance_method" title="#status (instance method)">- (String) <strong>status</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Returns the status of a player.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#toggle_check-instance_method" title="#toggle_check (instance method)">- (Object) <strong>toggle_check</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Clicks the select checkbox.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#uncheck-instance_method" title="#uncheck (instance method)">- (Object) <strong>uncheck</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Unchecks the select checkbox.</p>
</div></span>
  
</li>

      
    </ul>
  


  
  
  
  
  
  
  
  
  <h3 class="inherited">Methods inherited from <span class='object_link'><a href="" title="BaseComponent (class)">BaseComponent</a></span></h3>
  <p class="inherited"><span class='object_link'><a href="#exist%3F-instance_method" title="BaseComponent#exist? (method)">#exist?</a></span>, <span class='object_link'><a href="#initialize-instance_method" title="BaseComponent#initialize (method)">#initialize</a></span>, <span class='object_link'><a href="#present%3F-instance_method" title="BaseComponent#present? (method)">#present?</a></span>, <span class='object_link'><a href="#visible%3F-instance_method" title="BaseComponent#visible? (method)">#visible?</a></span></p>
<div id="constructor_details" class="method_details_list">
  <h2>Constructor Details</h2>
  
    <p class="notice">This class inherits a constructor from <span class='object_link'><a href="#initialize-instance_method" title="BaseComponent#initialize (method)">BaseComponent</a></span></p>
  
</div>


  <div id="instance_method_details" class="method_details_list">
    <h2>Instance Method Details</h2>

    
      <div class="method_details first">
  <h3 class="signature first" id="change_status-instance_method">
  
    - (<tt>Object</tt>) <strong>change_status</strong>(status) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Changes the status of a player</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>status</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The status to select</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


34
35
36
37</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_row_component.rb', line 34</span>

<span class='kw'>def</span> <span class='id identifier rubyid_change_status'>change_status</span><span class='lparen'>(</span><span class='id identifier rubyid_status'>status</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_link'>link</span><span class='lparen'>(</span><span class='label'>css:</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>td:nth-child(6) button</span><span class='tstring_end'>&#39;</span></span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_click'>click</span>
  <span class='gvar'>$browser</span><span class='period'>.</span><span class='id identifier rubyid_lis'>lis</span><span class='lparen'>(</span><span class='label'>css:</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>#invite-actions &gt; li</span><span class='tstring_end'>&#39;</span></span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_find'>find</span> <span class='lbrace'>{</span> <span class='op'>|</span><span class='id identifier rubyid_e'>e</span><span class='op'>|</span> <span class='id identifier rubyid_e'>e</span><span class='period'>.</span><span class='id identifier rubyid_text'>text</span> <span class='op'>==</span> <span class='id identifier rubyid_status'>status</span> <span class='rbrace'>}</span><span class='period'>.</span><span class='id identifier rubyid_click'>click</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="check-instance_method">
  
    - (<tt>Object</tt>) <strong>check</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Checks the select checkbox</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


40
41
42</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_row_component.rb', line 40</span>

<span class='kw'>def</span> <span class='id identifier rubyid_check'>check</span>
  <span class='id identifier rubyid_toggle_check'>toggle_check</span> <span class='kw'>unless</span> <span class='id identifier rubyid_select_checkbox'>select_checkbox</span><span class='period'>.</span><span class='id identifier rubyid_set?'>set?</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="name-instance_method">
  
    - (<tt>String</tt>) <strong>name</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns the name of a player</p>


  </div>
</div>
<div class="tags">
  
<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>Player&#39;s name</p>
</div>
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


10
11
12</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_row_component.rb', line 10</span>

<span class='kw'>def</span> <span class='id identifier rubyid_name'>name</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_link'>link</span><span class='lparen'>(</span><span class='label'>css:</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>td:nth-child(3) &gt; a</span><span class='tstring_end'>&#39;</span></span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_text'>text</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="number-instance_method">
  
    - (<tt>String</tt>) <strong>number</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns the status of a number</p>


  </div>
</div>
<div class="tags">
  
<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>Player&#39;s number</p>
</div>
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


16
17
18</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_row_component.rb', line 16</span>

<span class='kw'>def</span> <span class='id identifier rubyid_number'>number</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_link'>link</span><span class='lparen'>(</span><span class='label'>css:</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>td:nth-child(4)</span><span class='tstring_end'>&#39;</span></span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_text'>text</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="positions-instance_method">
  
    - (<tt>String</tt>) <strong>positions</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns the position(s) of a player</p>


  </div>
</div>
<div class="tags">
  
<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>Player&#39;s position(s)</p>
</div>
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


22
23
24</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_row_component.rb', line 22</span>

<span class='kw'>def</span> <span class='id identifier rubyid_positions'>positions</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_link'>link</span><span class='lparen'>(</span><span class='label'>css:</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>td:nth-child(5)</span><span class='tstring_end'>&#39;</span></span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_text'>text</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="status-instance_method">
  
    - (<tt>String</tt>) <strong>status</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns the status of a player</p>


  </div>
</div>
<div class="tags">
  
<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>Player&#39;s status</p>
</div>
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


28
29
30</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_row_component.rb', line 28</span>

<span class='kw'>def</span> <span class='id identifier rubyid_status'>status</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_link'>link</span><span class='lparen'>(</span><span class='label'>css:</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>td:nth-child(6) button</span><span class='tstring_end'>&#39;</span></span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_text'>text</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="toggle_check-instance_method">
  
    - (<tt>Object</tt>) <strong>toggle_check</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Clicks the select checkbox</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


50
51
52</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_row_component.rb', line 50</span>

<span class='kw'>def</span> <span class='id identifier rubyid_toggle_check'>toggle_check</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_label'>label</span><span class='lparen'>(</span><span class='label'>css:</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>td:nth-child(1) label</span><span class='tstring_end'>&#39;</span></span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_click'>click</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="uncheck-instance_method">
  
    - (<tt>Object</tt>) <strong>uncheck</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Unchecks the select checkbox</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


45
46
47</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_row_component.rb', line 45</span>

<span class='kw'>def</span> <span class='id identifier rubyid_uncheck'>uncheck</span>
  <span class='id identifier rubyid_toggle_check'>toggle_check</span> <span class='kw'>if</span> <span class='id identifier rubyid_select_checkbox'>select_checkbox</span><span class='period'>.</span><span class='id identifier rubyid_set?'>set?</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
  </div>


<h1>Class: PlayerTableComponent
  
  
  
</h1>

<dl class="box">
  
    <dt class="r1">Inherits:</dt>
    <dd class="r1">
      <span class="inheritName"><span class='object_link'><a href="" title="BaseComponent (class)">BaseComponent</a></span></span>
      
        <ul class="fullTree">
          <li>Object</li>
          
            <li class="next"><span class='object_link'><a href="" title="BaseComponent (class)">BaseComponent</a></span></li>
          
            <li class="next">PlayerTableComponent</li>
          
        </ul>
        <a href="#" class="inheritanceTree">show all</a>
      
      </dd>
    
  
  
    
  
    
  
  
  
    <dt class="r2 last">Defined in:</dt>
    <dd class="r2 last">components/player_table_component.rb</dd>
  
</dl>
<div class="clear"></div>

<h2>Overview</h2><div class="docstring">
  <div class="discussion">
    
<p>Class representing a player table</p>


  </div>
</div>
<div class="tags">
  
  <div class="examples">
    <p class="tag_title">Examples:</p>
    
      
        <p class="example_title"><div class='inline'>
<p>Element Definition</p>
</div></p>
      
      <pre class="example code"><code><span class='lbrace'>{</span><span class='label'>css:</span> <span class='id identifier rubyid_table'>table</span><span class='comma'>,</span> <span class='label'>index:</span> <span class='int'>1</span><span class='rbrace'>}</span>
<span class='lbrace'>{</span><span class='label'>css:</span> <span class='id identifier rubyid_table'>table</span><span class='lbracket'>[</span><span class='id identifier rubyid_attribute'>attribute</span><span class='op'>=</span><span class='tstring'><span class='tstring_beg'>&quot;</span><span class='tstring_content'>value</span><span class='tstring_end'>&quot;</span></span><span class='rbracket'>]</span><span class='rbrace'>}</span></code></pre>
    
  </div>


</div>






  
    <h2>
      Instance Method Summary
      <small>(<a href="#" class="summary_toggle">collapse</a>)</small>
    </h2>

    <ul class="summary">
      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#deselect_all-instance_method" title="#deselect_all (instance method)">- (Object) <strong>deselect_all</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Deselects all players.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#get_all_rows_by_name-instance_method" title="#get_all_rows_by_name (instance method)">- (Array&lt;PlayerRowComponent&gt;) <strong>get_all_rows_by_name</strong>(name) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Returns all rows in the table that matches a given name.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#get_all_rows_by_number-instance_method" title="#get_all_rows_by_number (instance method)">- (Array&lt;PlayerRowComponent&gt;) <strong>get_all_rows_by_number</strong>(number) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Returns all rows in the table that matches a given number.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#get_all_rows_by_position-instance_method" title="#get_all_rows_by_position (instance method)">- (PlayerRowComponent) <strong>get_all_rows_by_position</strong>(position) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Returns the first row in the table that includes a given position.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#get_all_rows_by_positions-instance_method" title="#get_all_rows_by_positions (instance method)">- (Array&lt;PlayerRowComponent&gt;) <strong>get_all_rows_by_positions</strong>(positions) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Returns all rows in the table that matches all given positions.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#get_first_row_by_name-instance_method" title="#get_first_row_by_name (instance method)">- (PlayerRowComponent) <strong>get_first_row_by_name</strong>(name) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Returns the first row in the table that matches a given name.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#get_first_row_by_number-instance_method" title="#get_first_row_by_number (instance method)">- (PlayerRowComponent) <strong>get_first_row_by_number</strong>(number) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Returns the first row in the table that matches a given number.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#get_first_row_by_position-instance_method" title="#get_first_row_by_position (instance method)">- (Array&lt;PlayerRowComponent&gt;) <strong>get_first_row_by_position</strong>(position) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Returns the first row in the table that includes a given position.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#get_first_row_by_positions-instance_method" title="#get_first_row_by_positions (instance method)">- (Array&lt;PlayerRowComponent&gt;) <strong>get_first_row_by_positions</strong>(positions) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Returns the first rows in the table that matches all given positions.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#has_player%3F-instance_method" title="#has_player? (instance method)">- (Boolean) <strong>has_player?</strong>(name) </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Does the table include a player with the given name?.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#select_all-instance_method" title="#select_all (instance method)">- (Object) <strong>select_all</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Selects all players.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#size-instance_method" title="#size (instance method)">- (Object) <strong>size</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Returns the number of players visible in the table.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#toggle_select_all-instance_method" title="#toggle_select_all (instance method)">- (Object) <strong>toggle_select_all</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Toggles the select all players option.</p>
</div></span>
  
</li>

      
    </ul>
  


  
  
  
  
  
  
  
  
  <h3 class="inherited">Methods inherited from <span class='object_link'><a href="" title="BaseComponent (class)">BaseComponent</a></span></h3>
  <p class="inherited"><span class='object_link'><a href="#exist%3F-instance_method" title="BaseComponent#exist? (method)">#exist?</a></span>, <span class='object_link'><a href="#initialize-instance_method" title="BaseComponent#initialize (method)">#initialize</a></span>, <span class='object_link'><a href="#present%3F-instance_method" title="BaseComponent#present? (method)">#present?</a></span>, <span class='object_link'><a href="#visible%3F-instance_method" title="BaseComponent#visible? (method)">#visible?</a></span></p>
<div id="constructor_details" class="method_details_list">
  <h2>Constructor Details</h2>
  
    <p class="notice">This class inherits a constructor from <span class='object_link'><a href="#initialize-instance_method" title="BaseComponent#initialize (method)">BaseComponent</a></span></p>
  
</div>


  <div id="instance_method_details" class="method_details_list">
    <h2>Instance Method Details</h2>

    
      <div class="method_details first">
  <h3 class="signature first" id="deselect_all-instance_method">
  
    - (<tt>Object</tt>) <strong>deselect_all</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Deselects all players</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


78
79
80</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_table_component.rb', line 78</span>

<span class='kw'>def</span> <span class='id identifier rubyid_deselect_all'>deselect_all</span>
  <span class='id identifier rubyid_toggle_select_all'>toggle_select_all</span> <span class='kw'>if</span> <span class='id identifier rubyid_select_all_checkbox'>select_all_checkbox</span><span class='period'>.</span><span class='id identifier rubyid_set?'>set?</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="get_all_rows_by_name-instance_method">
  
    - (<tt>Array&lt;<span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span>&gt;</tt>) <strong>get_all_rows_by_name</strong>(name) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns all rows in the table that matches a given name</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The name to match</p>
</div>
      
    </li>
  
</ul>

<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>Array&lt;<span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span>&gt;</tt>)</span>
      
      
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


20
21
22</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_table_component.rb', line 20</span>

<span class='kw'>def</span> <span class='id identifier rubyid_get_all_rows_by_name'>get_all_rows_by_name</span><span class='lparen'>(</span><span class='id identifier rubyid_name'>name</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_get_rows'>get_rows</span><span class='period'>.</span><span class='id identifier rubyid_find_all'>find_all</span> <span class='lbrace'>{</span> <span class='op'>|</span><span class='id identifier rubyid_player'>player</span><span class='op'>|</span> <span class='id identifier rubyid_player'>player</span><span class='period'>.</span><span class='id identifier rubyid_name'>name</span> <span class='op'>==</span> <span class='id identifier rubyid_name'>name</span> <span class='rbrace'>}</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="get_all_rows_by_number-instance_method">
  
    - (<tt>Array&lt;<span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span>&gt;</tt>) <strong>get_all_rows_by_number</strong>(number) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns all rows in the table that matches a given number</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>number</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The name to match</p>
</div>
      
    </li>
  
</ul>

<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>Array&lt;<span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span>&gt;</tt>)</span>
      
      
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


35
36
37
38</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_table_component.rb', line 35</span>

<span class='kw'>def</span> <span class='id identifier rubyid_get_all_rows_by_number'>get_all_rows_by_number</span><span class='lparen'>(</span><span class='id identifier rubyid_number'>number</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_number'>number</span> <span class='op'>=</span> <span class='id identifier rubyid_adjust_number'>adjust_number</span><span class='lparen'>(</span><span class='id identifier rubyid_number'>number</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_get_rows'>get_rows</span><span class='period'>.</span><span class='id identifier rubyid_find_all'>find_all</span> <span class='lbrace'>{</span> <span class='op'>|</span><span class='id identifier rubyid_player'>player</span><span class='op'>|</span> <span class='id identifier rubyid_player'>player</span><span class='period'>.</span><span class='id identifier rubyid_number'>number</span> <span class='op'>==</span> <span class='id identifier rubyid_number'>number</span> <span class='rbrace'>}</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="get_all_rows_by_position-instance_method">
  
    - (<tt><span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span></tt>) <strong>get_all_rows_by_position</strong>(position) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns the first row in the table that includes a given position</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>position</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The position to match</p>
</div>
      
    </li>
  
</ul>

<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt><span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span></tt>)</span>
      
      
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


50
51
52</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_table_component.rb', line 50</span>

<span class='kw'>def</span> <span class='id identifier rubyid_get_all_rows_by_position'>get_all_rows_by_position</span><span class='lparen'>(</span><span class='id identifier rubyid_position'>position</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_get_rows'>get_rows</span><span class='period'>.</span><span class='id identifier rubyid_find_all'>find_all</span> <span class='lbrace'>{</span> <span class='op'>|</span><span class='id identifier rubyid_player'>player</span><span class='op'>|</span> <span class='id identifier rubyid_player'>player</span><span class='period'>.</span><span class='id identifier rubyid_position'>position</span><span class='period'>.</span><span class='id identifier rubyid_include?'>include?</span> <span class='id identifier rubyid_position'>position</span> <span class='rbrace'>}</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="get_all_rows_by_positions-instance_method">
  
    - (<tt>Array&lt;<span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span>&gt;</tt>) <strong>get_all_rows_by_positions</strong>(positions) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns all rows in the table that matches all given positions</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>positions</span>
      
      
        <span class='type'>(<tt>Array&lt;String&gt;</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The positions to match</p>
</div>
      
    </li>
  
</ul>

<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>Array&lt;<span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span>&gt;</tt>)</span>
      
      
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


66
67
68
69
70</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_table_component.rb', line 66</span>

<span class='kw'>def</span> <span class='id identifier rubyid_get_all_rows_by_positions'>get_all_rows_by_positions</span><span class='lparen'>(</span><span class='id identifier rubyid_positions'>positions</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_get_rows'>get_rows</span><span class='period'>.</span><span class='id identifier rubyid_find_all'>find_all</span> <span class='kw'>do</span> <span class='op'>|</span><span class='id identifier rubyid_player'>player</span><span class='op'>|</span>
    <span class='id identifier rubyid_positions'>positions</span><span class='period'>.</span><span class='id identifier rubyid_all?'>all?</span> <span class='lbrace'>{</span> <span class='op'>|</span><span class='id identifier rubyid_position'>position</span><span class='op'>|</span> <span class='id identifier rubyid_player'>player</span><span class='period'>.</span><span class='id identifier rubyid_position'>position</span><span class='period'>.</span><span class='id identifier rubyid_include?'>include?</span> <span class='id identifier rubyid_position'>position</span> <span class='rbrace'>}</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="get_first_row_by_name-instance_method">
  
    - (<tt><span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span></tt>) <strong>get_first_row_by_name</strong>(name) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns the first row in the table that matches a given name</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The name to match</p>
</div>
      
    </li>
  
</ul>

<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt><span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span></tt>)</span>
      
      
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


13
14
15</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_table_component.rb', line 13</span>

<span class='kw'>def</span> <span class='id identifier rubyid_get_first_row_by_name'>get_first_row_by_name</span><span class='lparen'>(</span><span class='id identifier rubyid_name'>name</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_get_rows'>get_rows</span><span class='period'>.</span><span class='id identifier rubyid_find'>find</span> <span class='lbrace'>{</span> <span class='op'>|</span><span class='id identifier rubyid_player'>player</span><span class='op'>|</span> <span class='id identifier rubyid_player'>player</span><span class='period'>.</span><span class='id identifier rubyid_name'>name</span> <span class='op'>==</span> <span class='id identifier rubyid_name'>name</span> <span class='rbrace'>}</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="get_first_row_by_number-instance_method">
  
    - (<tt><span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span></tt>) <strong>get_first_row_by_number</strong>(number) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns the first row in the table that matches a given number</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>number</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The number to match</p>
</div>
      
    </li>
  
</ul>

<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt><span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span></tt>)</span>
      
      
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


27
28
29
30</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_table_component.rb', line 27</span>

<span class='kw'>def</span> <span class='id identifier rubyid_get_first_row_by_number'>get_first_row_by_number</span><span class='lparen'>(</span><span class='id identifier rubyid_number'>number</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_number'>number</span> <span class='op'>=</span> <span class='id identifier rubyid_adjust_number'>adjust_number</span><span class='lparen'>(</span><span class='id identifier rubyid_number'>number</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_get_rows'>get_rows</span><span class='period'>.</span><span class='id identifier rubyid_find'>find</span> <span class='lbrace'>{</span> <span class='op'>|</span><span class='id identifier rubyid_player'>player</span><span class='op'>|</span> <span class='id identifier rubyid_player'>player</span><span class='period'>.</span><span class='id identifier rubyid_number'>number</span> <span class='op'>==</span> <span class='id identifier rubyid_number'>number</span> <span class='rbrace'>}</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="get_first_row_by_position-instance_method">
  
    - (<tt>Array&lt;<span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span>&gt;</tt>) <strong>get_first_row_by_position</strong>(position) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns the first row in the table that includes a given position</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>position</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The position to match</p>
</div>
      
    </li>
  
</ul>

<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>Array&lt;<span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span>&gt;</tt>)</span>
      
      
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


43
44
45</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_table_component.rb', line 43</span>

<span class='kw'>def</span> <span class='id identifier rubyid_get_first_row_by_position'>get_first_row_by_position</span><span class='lparen'>(</span><span class='id identifier rubyid_position'>position</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_get_rows'>get_rows</span><span class='period'>.</span><span class='id identifier rubyid_find'>find</span> <span class='lbrace'>{</span> <span class='op'>|</span><span class='id identifier rubyid_player'>player</span><span class='op'>|</span> <span class='id identifier rubyid_player'>player</span><span class='period'>.</span><span class='id identifier rubyid_position'>position</span><span class='period'>.</span><span class='id identifier rubyid_include?'>include?</span> <span class='id identifier rubyid_position'>position</span> <span class='rbrace'>}</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="get_first_row_by_positions-instance_method">
  
    - (<tt>Array&lt;<span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span>&gt;</tt>) <strong>get_first_row_by_positions</strong>(positions) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns the first rows in the table that matches all given positions</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>positions</span>
      
      
        <span class='type'>(<tt>Array&lt;String&gt;</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The positions to match</p>
</div>
      
    </li>
  
</ul>

<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>Array&lt;<span class='object_link'><a href="" title="PlayerRowComponent (class)">PlayerRowComponent</a></span>&gt;</tt>)</span>
      
      
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


57
58
59
60
61</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_table_component.rb', line 57</span>

<span class='kw'>def</span> <span class='id identifier rubyid_get_first_row_by_positions'>get_first_row_by_positions</span><span class='lparen'>(</span><span class='id identifier rubyid_positions'>positions</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_get_rows'>get_rows</span><span class='period'>.</span><span class='id identifier rubyid_find'>find</span> <span class='kw'>do</span> <span class='op'>|</span><span class='id identifier rubyid_player'>player</span><span class='op'>|</span>
    <span class='id identifier rubyid_positions'>positions</span><span class='period'>.</span><span class='id identifier rubyid_all?'>all?</span> <span class='lbrace'>{</span> <span class='op'>|</span><span class='id identifier rubyid_position'>position</span><span class='op'>|</span> <span class='id identifier rubyid_player'>player</span><span class='period'>.</span><span class='id identifier rubyid_position'>position</span><span class='period'>.</span><span class='id identifier rubyid_include?'>include?</span> <span class='id identifier rubyid_position'>position</span> <span class='rbrace'>}</span>
  <span class='kw'>end</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="has_player?-instance_method">
  
    - (<tt>Boolean</tt>) <strong>has_player?</strong>(name) 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Does the table include a player with the given name?</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The name of a player to find</p>
</div>
      
    </li>
  
</ul>

<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>Boolean</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>Does the table include a player with the given name?</p>
</div>
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


90
91
92</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_table_component.rb', line 90</span>

<span class='kw'>def</span> <span class='id identifier rubyid_has_player?'>has_player?</span><span class='lparen'>(</span><span class='id identifier rubyid_name'>name</span><span class='rparen'>)</span>
  <span class='op'>!</span><span class='id identifier rubyid_get_rows'>get_rows</span><span class='period'>.</span><span class='id identifier rubyid_find'>find</span> <span class='lbrace'>{</span> <span class='op'>|</span><span class='id identifier rubyid_player'>player</span><span class='op'>|</span> <span class='id identifier rubyid_player'>player</span><span class='period'>.</span><span class='id identifier rubyid_name'>name</span> <span class='op'>==</span> <span class='id identifier rubyid_name'>name</span> <span class='rbrace'>}</span><span class='period'>.</span><span class='id identifier rubyid_nil?'>nil?</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="select_all-instance_method">
  
    - (<tt>Object</tt>) <strong>select_all</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Selects all players</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


73
74
75</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_table_component.rb', line 73</span>

<span class='kw'>def</span> <span class='id identifier rubyid_select_all'>select_all</span>
  <span class='id identifier rubyid_toggle_select_all'>toggle_select_all</span> <span class='kw'>unless</span> <span class='id identifier rubyid_select_all_checkbox'>select_all_checkbox</span><span class='period'>.</span><span class='id identifier rubyid_set?'>set?</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="size-instance_method">
  
    - (<tt>Object</tt>) <strong>size</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns the number of players visible in the table.  Doesn&#39;t go past
pagination</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


95
96
97</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_table_component.rb', line 95</span>

<span class='kw'>def</span> <span class='id identifier rubyid_size'>size</span>
  <span class='id identifier rubyid_get_rows'>get_rows</span><span class='period'>.</span><span class='id identifier rubyid_size'>size</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="toggle_select_all-instance_method">
  
    - (<tt>Object</tt>) <strong>toggle_select_all</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Toggles the select all players option</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


83
84
85</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/player_table_component.rb', line 83</span>

<span class='kw'>def</span> <span class='id identifier rubyid_toggle_select_all'>toggle_select_all</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_label'>label</span><span class='lparen'>(</span><span class='label'>css:</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>thead &gt; tr &gt; th:nth-child(1) &gt; label</span><span class='tstring_end'>&#39;</span></span><span class='rparen'>)</span><span class='period'>.</span><span class='id identifier rubyid_click'>click</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
  </div>


<h1>Class: AddPlayerRowComponent
  
  
  
</h1>

<dl class="box">
  
    <dt class="r1">Inherits:</dt>
    <dd class="r1">
      <span class="inheritName"><span class='object_link'><a href="" title="BaseComponent (class)">BaseComponent</a></span></span>
      
        <ul class="fullTree">
          <li>Object</li>
          
            <li class="next"><span class='object_link'><a href="" title="BaseComponent (class)">BaseComponent</a></span></li>
          
            <li class="next">AddPlayerRowComponent</li>
          
        </ul>
        <a href="#" class="inheritanceTree">show all</a>
      
      </dd>
    
  
  
    
  
    
  
  
  
    <dt class="r2 last">Defined in:</dt>
    <dd class="r2 last">components/add_player_row_component.rb</dd>
  
</dl>
<div class="clear"></div>

<h2>Overview</h2><div class="docstring">
  <div class="discussion">
    
<p>Add Player Row object</p>


  </div>
</div>
<div class="tags">
  
  <div class="examples">
    <p class="tag_title">Examples:</p>
    
      
        <p class="example_title"><div class='inline'>
<p>element definition</p>
</div></p>
      
      <pre class="example code"><code><span class='lbrace'>{</span><span class='label'>css:</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_content'>form[name=&quot;playerForm&quot;]</span><span class='tstring_end'>&#39;</span></span><span class='rbrace'>}</span></code></pre>
    
  </div>


</div>






  
    <h2>
      Instance Method Summary
      <small>(<a href="#" class="summary_toggle">collapse</a>)</small>
    </h2>

    <ul class="summary">
      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#email-instance_method" title="#email (instance method)">- (String) <strong>email</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>The name in the form.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#email%3D-instance_method" title="#email= (instance method)">- (Object) <strong>email=</strong>(email) </a>
    

    
      (also: #set_email)
    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Sets the email.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#empty%3F-instance_method" title="#empty? (instance method)">- (Boolean) <strong>empty?</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Checks if the row has an empty name and email.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#name-instance_method" title="#name (instance method)">- (String) <strong>name</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>The name in the form.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#name%3D-instance_method" title="#name= (instance method)">- (Object) <strong>name=</strong>(name) </a>
    

    
      (also: #set_name)
    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Sets the name.</p>
</div></span>
  
</li>

      
        <li class="public ">
  <span class="summary_signature">
    
      <a href="#remove-instance_method" title="#remove (instance method)">- (Object) <strong>remove</strong> </a>
    

    
  </span>
  
  
  
  
  
  
  

  
    <span class="summary_desc"><div class='inline'>
<p>Removes the row.</p>
</div></span>
  
</li>

      
    </ul>
  


  
  
  
  
  
  
  
  
  <h3 class="inherited">Methods inherited from <span class='object_link'><a href="" title="BaseComponent (class)">BaseComponent</a></span></h3>
  <p class="inherited"><span class='object_link'><a href="#exist%3F-instance_method" title="BaseComponent#exist? (method)">#exist?</a></span>, <span class='object_link'><a href="#initialize-instance_method" title="BaseComponent#initialize (method)">#initialize</a></span>, <span class='object_link'><a href="#present%3F-instance_method" title="BaseComponent#present? (method)">#present?</a></span>, <span class='object_link'><a href="#visible%3F-instance_method" title="BaseComponent#visible? (method)">#visible?</a></span></p>
<div id="constructor_details" class="method_details_list">
  <h2>Constructor Details</h2>
  
    <p class="notice">This class inherits a constructor from <span class='object_link'><a href="#initialize-instance_method" title="BaseComponent#initialize (method)">BaseComponent</a></span></p>
  
</div>


  <div id="instance_method_details" class="method_details_list">
    <h2>Instance Method Details</h2>

    
      <div class="method_details first">
  <h3 class="signature first" id="email-instance_method">
  
    - (<tt>String</tt>) <strong>email</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns The name in the form</p>


  </div>
</div>
<div class="tags">
  
<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The name in the form</p>
</div>
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


38
39
40</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/add_player_row_component.rb', line 38</span>

<span class='kw'>def</span> <span class='id identifier rubyid_email'>email</span>
  <span class='id identifier rubyid_email_element'>email_element</span><span class='period'>.</span><span class='id identifier rubyid_text'>text</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="email=-instance_method">
  
    - (<tt>Object</tt>) <strong>email=</strong>(email) 
  

  
    <span class="aliases">Also known as:
    <span class="names"><span id='set_email-instance_method'>set_email</span></span>
    </span>
  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Sets the email</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>email</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The email of the player</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


16
17
18</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/add_player_row_component.rb', line 16</span>

<span class='kw'>def</span> <span class='id identifier rubyid_email='>email=</span><span class='lparen'>(</span><span class='id identifier rubyid_email'>email</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_email_element'>email_element</span><span class='period'>.</span><span class='id identifier rubyid_set'>set</span> <span class='id identifier rubyid_email'>email</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="empty?-instance_method">
  
    - (<tt>Boolean</tt>) <strong>empty?</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Checks if the row has an empty name and email</p>


  </div>
</div>
<div class="tags">
  
<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>Boolean</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>Is the row empty?</p>
</div>
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


28
29
30</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/add_player_row_component.rb', line 28</span>

<span class='kw'>def</span> <span class='id identifier rubyid_empty?'>empty?</span>
  <span class='id identifier rubyid_name'>name</span> <span class='op'>==</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_end'>&#39;</span></span> <span class='op'>&amp;&amp;</span> <span class='id identifier rubyid_email'>email</span> <span class='op'>==</span> <span class='tstring'><span class='tstring_beg'>&#39;</span><span class='tstring_end'>&#39;</span></span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="name-instance_method">
  
    - (<tt>String</tt>) <strong>name</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Returns The name in the form</p>


  </div>
</div>
<div class="tags">
  
<p class="tag_title">Returns:</p>
<ul class="return">
  
    <li>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The name in the form</p>
</div>
      
    </li>
  
</ul>

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


33
34
35</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/add_player_row_component.rb', line 33</span>

<span class='kw'>def</span> <span class='id identifier rubyid_name'>name</span>
  <span class='id identifier rubyid_name_element'>name_element</span><span class='period'>.</span><span class='id identifier rubyid_text'>text</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="name=-instance_method">
  
    - (<tt>Object</tt>) <strong>name=</strong>(name) 
  

  
    <span class="aliases">Also known as:
    <span class="names"><span id='set_name-instance_method'>set_name</span></span>
    </span>
  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Sets the name</p>


  </div>
</div>
<div class="tags">
  <p class="tag_title">Parameters:</p>
<ul class="param">
  
    <li>
      
        <span class='name'>name</span>
      
      
        <span class='type'>(<tt>String</tt>)</span>
      
      
      
        &mdash;
        <div class='inline'>
<p>The name of the player</p>
</div>
      
    </li>
  
</ul>


</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


9
10
11</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/add_player_row_component.rb', line 9</span>

<span class='kw'>def</span> <span class='id identifier rubyid_name='>name=</span><span class='lparen'>(</span><span class='id identifier rubyid_name'>name</span><span class='rparen'>)</span>
  <span class='id identifier rubyid_name_element'>name_element</span><span class='period'>.</span><span class='id identifier rubyid_set'>set</span> <span class='id identifier rubyid_name'>name</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
      <div class="method_details ">
  <h3 class="signature " id="remove-instance_method">
  
    - (<tt>Object</tt>) <strong>remove</strong> 
  

  

  
</h3><div class="docstring">
  <div class="discussion">
    
<p>Removes the row</p>


  </div>
</div>
<div class="tags">
  

</div><table class="source_code">
  <tr>
    <td>
      <pre class="lines">


22
23
24</pre>
    </td>
    <td>
      <pre class="code"><span class="info file"># File 'components/add_player_row_component.rb', line 22</span>

<span class='kw'>def</span> <span class='id identifier rubyid_remove'>remove</span>
  <span class='id identifier rubyid_base_element'>base_element</span><span class='period'>.</span><span class='id identifier rubyid_button'>button</span><span class='period'>.</span><span class='id identifier rubyid_click'>click</span>
<span class='kw'>end</span></pre>
    </td>
  </tr>
</table>
</div>
    
  </div>


    </div>

    <div id="footer">
  Generated on Tue Oct  6 09:14:54 2015 by
  <a href="http://yardoc.org" title="Yay! A Ruby Documentation Tool" target="_parent">yard</a>
  0.8.7.6 (ruby-2.2.3).
</div>

  </body>
</html>
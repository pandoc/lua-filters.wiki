In principle it is easy to check what kind of element you are dealing with: just inspect the value of the `tag` field:

``````lua
'OrderedList' == elem.tag
``````

In practice there are however two things you may need to do before that to make
sure that you don't get a runtime error:

1.  Check that the value is a table so that you don't get an error when
    trying to access the `tag` field.

    ``````lua
    'table' == type(value)
    ``````

2.  Check that the value of the `tag` field is a string so that you don't
    get an error when trying e.g. a pattern match against it.

    ``````lua
    'string' == type(elem.tag)
    ``````

    You can do this, but it's ugly and not very precise:

    ``````lua
    tostring(elem.tag):match'^Raw'
    ``````

If you do an equality check you can skip the string checking step, but you can
end up with long, ugly conditionals all the same:

``````lua
if 'table' == type(v) and('RawBlock' == v.tag or 'RawInline' == v.tag) then
``````

Below is a function `is_elem` which encapsulates all these steps. It can
be used to
determine whether a value is (likely to be) a Pandoc element object,
either whether it is an element at all, what kind of element it is or which of a list of types it is:

``````lua
if is_elem(value) then dosomething(value) end

local tag = is_elem(value)

if is_elem(value, 'Link', 'Image', 'Span') then
``````

The function first
checks whether the given value is a table, and then  whether it has a field `tag`,
the value of which is a string. If either of these is not the case it returns
`false`. If these checks both succed and it was called with a single argument
it returns the tag.
If called with more than one argument it also checks if the tag is
equal to any of the extra arguments. If it is the tag is returned; if it is
not `nil` is returned.

``````lua
--- Get the Lua filter object type of a value.
--@param `value` value to check
--@param[opt] tags one or more tags to compare (varargs)
--@return if `value` is not a table: `false`
--@return if `value.tag` is not a string: `false`
--@return if `tags` is given and no tag matches: `nil`
--@return otherwise: `value.tag`

local function is_elem (value, ...)
  if 'table' ~= type(value) then return false end
  local tag = value.tag
  if 'string' ~= type(tag) then return false end
  local tags = table.pack(...)
  if #tags > 0 then
    for _,t in ipairs(tags) do
      if t == tag then return tag end
    end
    return nil
  end
  return tag
end
``````


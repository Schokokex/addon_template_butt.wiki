```lua
-- This file uses "Class = require 'Class'" notation. You can change by making Class not local here.

local HELP = "Usage: myClass = Class { [abstract = false], [final = false], [extends = nil], [statics = {}], [con = foo]}"

local function Class(o)
	if "table"~=type(o) then error(HELP, 2) end
	
	local final = o.final or o.f or false
	local abstract = o.abstract or o.a or false
	local baseClass = o.extends or o.extend or o.e or {}
	local userConst = o.constructor or o.const or o.con or o.c
	local statics = o.statics or o.static or o.s or {}

	if "table"~=type(baseClass) then error("Cant extend this.", 2) end
	if abstract and "function"==type(userConst) then error("Abstract Class cant have a constructor.", 2) end
	if abstract and final then error("Abstract static methods cant be called. So why abstract and final?", 2) end
	if "table"~=type(statics) then error("[s]tatics must be a table.", 2) end
	if "function"~=type(userConst) and userConst then error("[c]on]structor must be a function", 2) end

	local newC = {}
	for k,v in pairs(statics) do newC[k] = v end

	local objConstructor = abstract or function(...)
		local newO = {}
		setmetatable(newO,{
			__metatable = false,
			__index = newC
		})
		if userConst then userConst(...) end
		return newO
	end

	setmetatable(newC,{
		__metatable = false,
		__index = baseClass,
		__call = objConstructor
	})

	if final then return objConstructor end

	return newC
end


return Class
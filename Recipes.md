## A cycle command.

Select the next `Mark` in the marks list.

```lua
local index = 0

vim.api.nvim_create_user_command("CycleMarkP", function()
  local _, bundle = require("track.util").root_and_bundle()
  if not bundle then return end
  index = math.max(index, math.min(#bundle.views, index)) % #bundle.views + 1
  vim.cmd.SelectMark(index)
end, {})

vim.api.nvim_create_user_command("CycleMarkN", function()
  local _, bundle = require("track.util").root_and_bundle()
  if not bundle then return end
  index = (index - 2 + #bundle.views) % #bundle.views + 1
  vim.cmd.SelectMark(index)
end, {})
```

## Select shortcuts.

```lua
for serial = 1, 9 do
  local key = tostring(serial)
  vim.keymap.set("n", "<space>" .. serial, "<cmd>SelectMark " .. serial .. "<cr>")
end
```
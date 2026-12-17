# Selection, remote sessions and Neovim

This page covers where `prefix+a` gets its text, how to annotate on a remote Herdr server, and
how to annotate from Neovim.

## Where the text comes from

`annotate.capture` uses the first of these that has text:

1. The selection Herdr passes to the action.
2. A selection file written in the last 15 seconds by the older Neovim mapping (see
   [below](#older-mapping)).
3. The system clipboard.

The plugin cannot read selection state from Neovim or another terminal application by itself.
The [Neovim mapping](#neovim) sends the selection for it.

## Remote sessions

Over SSH or `herdr --remote`, the plugin runs on the server. A headless server has no clipboard
to fall back to, so the plugin gets text only when Herdr passes the selection to the action. On
Herdr 0.9.5:

| Selection | `prefix+a` | `herdr plugin action invoke annotate.capture` |
|---|---|---|
| Copy mode (`prefix+[`, `v`, move) | Works | No text |
| Mouse drag | No text: the prefix keypress clears the selection ([herdrdev/herdr#3380](https://github.com/herdrdev/herdr/issues/3380)) | No text |

So on a remote server, either:

- select in copy mode: `prefix+[`, move to the start, `v`, move to the end, then `prefix+a`.
  You do not need to leave copy mode first; or
- in Neovim, use the [mapping below](#neovim). It puts the selection in the request it sends to
  Herdr, so no clipboard or file is involved.

Since Herdr 0.9.0 the attached client holds the selection, not the server. So
`herdr plugin action invoke` from a shell, or from `ssh <host>`, no longer sees it. The old
`ssh <host> herdr plugin action invoke annotate.capture` workaround works only on Herdr 0.8.2
and earlier.

Bind the plugin keys on the server, and attach with
`herdr --remote <host> --remote-keybindings server`. Without the flag, `herdr --remote` uses
your local keys and drops plugin bindings.

## Neovim

Add this visual-mode mapping to `~/.config/nvim/lua/config/keymaps.lua` for LazyVim, or to
`init.lua`:

```lua
vim.keymap.set("x", "<leader>a", function()
  -- Send the selection with the request to Herdr: no clipboard, so headless servers work too.
  vim.cmd('normal! "zy')
  local socket = os.getenv("HERDR_SOCKET_PATH")
  if not socket or socket == "" then
    return vim.notify("Herdr Annotate: run Neovim inside a Herdr pane", vim.log.levels.WARN)
  end
  local reply, done = "", false
  local ok, channel = pcall(vim.fn.sockconnect, "pipe", socket, {
    on_data = function(id, data)
      reply = reply .. table.concat(data, "\n")
      if done or (#data == 1 and data[1] ~= "") then return end -- wait for the whole line
      done = true
      vim.schedule(function()
        pcall(vim.fn.chanclose, id)
        local decoded, response = pcall(vim.json.decode, (reply:gsub("\n.*", "")))
        if decoded and type(response) == "table" and response.error then
          vim.notify("Herdr Annotate: " .. tostring(response.error.message), vim.log.levels.ERROR)
        end
      end)
    end,
  })
  if not ok or channel == 0 then
    return vim.notify("Herdr Annotate: cannot reach Herdr at " .. socket, vim.log.levels.ERROR)
  end
  vim.fn.chansend(channel, vim.json.encode({
    id = "nvim-annotate",
    method = "plugin.action.invoke",
    params = { action_id = "annotate.capture", context = { selected_text = vim.fn.getreg("z") } },
  }) .. "\n")
end, { desc = "Annotate in Herdr" })
```

Select text with the mouse or Visual mode, then press `<leader>a`. LazyVim uses `Space` as
`<leader>` by default. The mapping sends the selection as `selected_text` in a
`plugin.action.invoke` request on Herdr's socket (`$HERDR_SOCKET_PATH`), so it works the same
on a headless server. It keeps mouse support and leaves normal Neovim commands unchanged.

### Older mapping

An earlier mapping wrote the selection to `$XDG_RUNTIME_DIR/herdr-annotate-<uid>/selection` and
ran `herdr plugin action invoke`. The plugin still reads that file. When `XDG_RUNTIME_DIR` is not
set, though, the old mapping writes to Neovim's own temporary folder and the plugin never sees
the file. Replace it with the mapping above.

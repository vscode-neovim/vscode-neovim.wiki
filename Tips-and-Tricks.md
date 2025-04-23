## Cursor based scroll

vscode-neovim extension provides a `<C-U>`/`<C-D>` and `<C-F>`/`<C-B>` keymaps to scroll a buffer in vscode, however the buffer scrolls dragging the cursor making the jump hard to follow and unintuitive specially when scrolling more than a page of content.

It is possible to create a scroll function based on the cursor position with the following snippet:

```lua
-- scroll.lua

-- How much to scroll on every key press. Update as you like.
local jumpStep = 8
-- Throttle speed. Uncomment js code below if you would
-- like to decrease the speed of the scrolling when holding a key.
local delay = 30

---Initialize the scroll object
---@param opts? { jumpStep: integer; delay: integer }
local registerScroll = function (opts)
  opts = opts or {}

  require('vscode').eval([[
    if (globalThis._vscode_scroll) return

    const jumpStep = args?.jumpStep ?? 8;

    // Uncomment below and wrap scroll_up/scroll_down functions
    // to decrease the speed if the scroll.

    // const delay = args?.delay ?? 30; // 40;

    // const throttleFn = (fn, time) => {
    //   let timerFlag = null; // Variable to keep track of the timer

    //   // Returning a throttled version
    //   return (...args) => {
    //     if (timerFlag !== null) { // If there is a timer currently running
    //       return
    //     }

    //     fn(...args); // Execute the main function
    //     timerFlag = setTimeout(() => { // Set a timer to clear the timerFlag after the specified delay
    //       timerFlag = null; // Clear the timerFlag to allow the main function to be executed again
    //     }, time);
    //   };
    // };

    const scroll_down = () => {
      const scroll = globalThis._vscode_scroll;
      if (!scroll) return

      const current = scroll.get_curr_line();
      const eof = scroll.get_total_lines();

      if (current === eof) {
        return;
      }

      const { doubleJump, halfJump } = scroll;

      if (current <= doubleJump) {
        vscode.commands.executeCommand('cursorMove', {
          to: 'down', value: scroll.halfJump,
        });
      } else if (current >= (eof - doubleJump)) {
        vscode.commands.executeCommand('editorScroll', {
          to: 'down', by: 'line', value: scroll.halfJump, revealCursor: true,
        });
        vscode.commands.executeCommand('cursorMove', {
          to: 'down', value: scroll.halfJump,
        });
      } else {
        vscode.commands.executeCommand('editorScroll', {
          to: 'down', by: 'line', value: scroll.jumpStep, revealCursor: true,
        });
        vscode.commands.executeCommand('cursorMove', {
          to: 'down', value: scroll.jumpStep,
        });
      }
    };

    const scroll_up = () => {
      const scroll = globalThis._vscode_scroll;
      if (!scroll) return

      const current = scroll.get_curr_line();

      if (current === 1) {
        return;
      }

      const eof = scroll.get_total_lines();
      const { doubleJump, halfJump } = scroll;

      if ((current <= doubleJump) || (current >= (eof - doubleJump))) {
        vscode.commands.executeCommand('editorScroll', {
          to: 'up', by: 'line', value: scroll.halfJump, revealCursor: true,
        });
        vscode.commands.executeCommand('cursorMove', {
          to: 'up', value: scroll.halfJump,
        });
      } else {
        vscode.commands.executeCommand('editorScroll', {
          to: 'up', by: 'line', value: scroll.jumpStep, revealCursor: true,
        });
        vscode.commands.executeCommand('cursorMove', {
          to: 'up', value: scroll.jumpStep,
        });
      }
    };

    globalThis._vscode_scroll = {
      jumpStep,
      halfJump: Math.floor(jumpStep / 2),
      doubleJump: jumpStep * 2,
      scroll_down,
      scroll_up,
      // scroll_down: throttleFn(scroll_down, delay),
      // scroll_up: throttleFn(scroll_up, delay),
      get_curr_line: () => {
        const line = vscode.window.activeTextEditor?.selection?.active?.line ||
          vscode.window.activeTextEditor?.selection?.start?.line;

        if (line != null) return line + 1
      },
      get_total_lines: () => {
        return vscode.window.activeTextEditor?.document?.lineCount;
      },
    }
  ]], {
    args = {
      jumpStep = opts.jumpStep,
      delay = opts.delay,
    }
  })
end

local scroll_down = function ()
  require('vscode').eval([[
    globalThis?._vscode_scroll?.scroll_down?.();
  ]])
end

local scroll_up = function ()
  require('vscode').eval([[
    globalThis?._vscode_scroll?.scroll_up?.();
  ]])
end

-- Initialice
registerScroll({
  jumpStep = jumpStep,
  delay = delay,
})

return {
  scroll_up = scroll_up,
  scroll_down = scroll_down,
}
```

Update the value of `jumpStep` to your preference. It has a default of 8 lines.
It the scroll seems to fast, uncomment the js code of the `throttleFn`. The default `delay` is 30ms but you can increase it to slows the scroll rate.

The snippet is intended to be used with `editor.cursorSmoothCaretAnimation` setting to smooth the scrolling effect. It is also possible to enable `editor.smoothScrolling`, however be aware that `<C-U>`/`<C-D>` and `<C-F>`/`<C-B>` don't play very nice with it.

### Keymaps

You can use now set some keymaps to call the scroll function

```lua
vim.keymap.set({ 'n', 'x' }, '<C-up>', function ()
  require('<something>.scroll').scroll_up()
end, {})
vim.keymap.set({ 'n', 'x' }, '<C-down>', function ()
  require('<something>.scroll').scroll_down()
end, {})
```

> [!IMPORTANT]
> While you can bind the keys in visual/select mode, the selection will be cancelled as soon as you start scrolling. The same thing happens with `<C-U>`/`<C-D>` and `<C-F>`/`<C-B>`.

### Demo

![Code_VcwMuoX6a8](https://github.com/user-attachments/assets/c8a6558f-12c0-4aba-a9fc-72a86e2190c9)


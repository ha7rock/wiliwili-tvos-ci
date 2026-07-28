# WP14 - tvOS refresh focus navigation

Baseline: `feature/siri-remote-play-pause@7d23a91f3cceb13aa246bee61cd6b3a0548dc127`

Patch: `patches/0012-wiliwili-tvos-refresh-focus.patch`

## Upstream behavior

The bottom-right refresh button was introduced by upstream commit
`b56d37bf1a0517e92d926949b416708b3029da24` for touchscreen users. It registers
a click action but is not focusable. Game controllers refresh with `BUTTON_X`.

WP14 does not classify this as an upstream bug fix. It adds a tvOS-only focus
route for Siri Remote users while preserving the original behavior elsewhere.

## Interaction

- From the actual rightmost video card in any row, press RIGHT to focus Refresh.
- This also handles an incomplete final row.
- From Refresh, press LEFT to return to the grid's last focused card.
- Press Select on Refresh to run the existing refresh callback.
- After refreshed videos load, focus moves to the first video at the top-left.
- Loading, empty, and error states do not leave a stale pending focus jump.
- The existing game-controller X action remains unchanged.
- Non-tvOS builds keep the upstream touch-only refresh button.

## Validation

1. Test RIGHT from the first, middle, and last visible rows.
2. Test an incomplete final row.
3. Test LEFT from Refresh returns to the originating list focus.
4. Test Select refreshes once and shows the existing rotation animation.
5. Confirm focus lands on the refreshed top-left video, not the Recommend tab.
6. Test empty/error refresh does not affect focus after a later list update.
7. Test non-rightmost cards continue normal horizontal navigation.
8. Regress Siri Remote four directions, Select, Menu, and Play/Pause.
9. Regress game-controller X refresh and its existing focus behavior.

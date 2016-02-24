Player input devices range from:
- Mouse n Keyboards
- Gamepads
- Other

A base class  PlayerInputDevice governs the inputs gathered from its associated device. The game querries these inputs when needed ( usually every frame ).

The input gathered from these devices is tied into a more singular singal called a PlayerInputActions.

PlayerInputActions:
- Proceed (menu)
- Back ( menu )
- Naviate Up/down/left/right ( menu )
- Attack P.
- Attack S.
- Walk...
- Look...

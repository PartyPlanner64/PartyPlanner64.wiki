Support was added for **additional backgrounds** for boards. This allows for custom boards to use different backgrounds throughout a game.

> Additional background support is shown when enabling the "advanced" settings.

> Additional background support is not yet available for MP2.

## Adding additional backgrounds

Additional backgrounds can be added underneath Board Properties.

![Additional Boards UI](https://i.imgur.com/rtiNiaFl.png)

To see the additional background in the editor (instead of the main one) click and hold the background that you added.

## Choosing the background

In order to use an additional background during gameplay, you must write a small bit of code. Click the gear icon beside the "Additional backgrounds" area to access the code editor.

You must write a function that returns which background to use, in either C or MIPS. The logic you write can be as elaborate as you'd like. 

When writing in MIPS, standard function conventions should be followed. You must return a numeric value in the V0 register.

The default C and MIPS code provided is as follows. These codes simply always pick the main background.

```c
int PickBackground() {
    return DEFAULT_BG;
}
```

```
ADDIU SP SP -4
SW RA 0(SP)

; Return the background index in V0.
LI V0 DEFAULT_BG

LW RA 0(SP)
JR RA
ADDIU SP SP 4
```

The `DEFAULT_BG` value is a special constant provided inside this function, representing the default main background. So the code above returns that constant to indicate the default background should be used.

To pick one of the additional backgrounds, you can use special `ADDITIONAL_BG_#` constants provided by the editor. For example, if you have two additional backgrounds, symbols `ADDITIONAL_BG_1` and `ADDITIONAL_BG_2` will be available.

The `DEFAULT_BG` and `ADDITIONAL_BG_X` symbols are available across any custom events you write as well. You might use these to dynamically change the board background for example.

See the events repository for [some additional background code examples](https://github.com/PartyPlanner64/events/tree/master/Additional%20Background%20Examples).
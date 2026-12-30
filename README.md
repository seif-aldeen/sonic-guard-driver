# Sonic Guard ultrasonic driver

**Design review** &nbsp; · &nbsp; [Full case study](https://seif-aldeen.github.io/project.html?id=sonic-guard)

## How does the transducer affect the board design?

The supply and output stage must be reviewed together with the selected transducer. This public summary covers layout work only.

## My contribution

I mapped firmware signals, placed the power components and routed the two-layer board.

## Engineering decisions

Transducer selection affects the drive stage, so the output still needs checking against the selected part.

> PWM control → H-bridge → transducer  
> Boost supply → output stage

## Validation

The layout is under review. Measurements on the new design are needed to verify supply behavior, temperature and acoustic output.

**Tools** &nbsp; KiCad, H-bridge, PWM

[Portfolio](https://seif-aldeen.github.io/) · [More engineering projects](https://github.com/seif-aldeen)

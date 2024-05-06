Qmdev .cfg files are located inside folder cfg.
the naming convention is qmdev-*.cfg.

Starting from Qmdev 6.0, .cfg files have been removed, they have been integrated into .lua files, invoke API uluaQmdevConfig() will do the same

example:

    uluaQmdevConfig(5, 'DFKEY;0;1;0;"ixeg/733/FMC/cdu1_lsk_1L"')


# Quickmade devices id

    Qgmc710=1
    Qmcp737c=2
    Qg1k_pfd=3
    Qg1k_mfd=4

    Qcdu_b737=5
    Qcdu_a320=6

    Qfcu=7
    Qmpe=8

First officer mode

    Qcdu_b737=0x105
    Qcdu_a320=0x106


 
# \#
line comments must line start with #

example:

    # changed by cpuwolf

# DEVICE (deprecated)
it matches Quickmade product name

example:

    DEVICE;"QMCP737C"

# MATCH (deprecated)
this .cfg file line matches aircraft ICAO and tailnumber

example

    MATCH;"B738";"ZB738"

# FATCH (deprecated)
this .cfg line matches the aircraft file name

example

    FATCH;"777-200ER_xp11.acf"

# ROTATE
rotatory knob definition

## format
ROTATE;''data type'';''decrease knob index'';''increase knob index'';''fast step'';''small step'';''rotate mode'';''min value'';''max value'';''dataref string''

### ''data type''
* "i": integer
* "f": float

### ''rotate mode''
* 0: ignore ''min value'' ''max value''
* 1: use ''min value'' ''max value''
* 2: use ''min value'' ''max value'', and round back

example

    ROTATE;"i";0;1;5;1;0;0;360;"laminar/B738/autopilot/course_pilot"
    ROTATE;"f";24;25;300.0;100.0;1;-6000;6000;"sim/cockpit/autopilot/vertical_velocity"

# ASSIGN
define key assignment when auto key assignment is triggered

## hints

if you have one key both having ASSIGN and ROTATE, then ASSIGN will not take effects

## format
ASSIGN;''knob index'';''dataref string''

example

    ASSIGN;5;"sim/none/none"

# DFKEY

binding a key to a dataref, toggle a dataref value.
you know, usually a key can only binding to a command, not a dataref

## format
DFKEY;''knob index'';''pressed value'';''release value'';''dataref string''

example

    DFKEY;23;1;0;"757Avionics/CDU/mcdu_menu"


# TDFKEY

binding a key to a dataref, toggle a dataref value.

## format
TDFKEY;''knob index'';''dataref string''

example

    TDFKEY;6;"anim/186/button"
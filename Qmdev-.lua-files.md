
# where are .lua files #

.lua file are located at

X-Plane 11\Resources\plugins\qmdev\data

# ulua APIs #

ulua is built in qmdev.
The best way to study ulua is to read existing .lua files. We have given lots of examples for variant aircrafts

## uluaLog ##
debug messages, which be examined in X-Plane 11 debug log file-log.txt

example

    uluaLog(string.format('cpuwolf %f %f = "%s"\n', b, fq, dirname .. planeicaoval))

## uluaAddDoLoop ##

example

    uluaAddDoLoop("LED_UPD()")

## uluasetTimeout ##
delay function execution

example

    uluasetTimeout("timer_cbfunc()", 5000)

## uluaFind ##

example

    fhandle = uluaFind("sim/cockpit/electrical/battery_on")
    df_hg = uluaFind("sim/cockpit2/gauges/actuators/barometer_setting_in_hg_pilot")

## uluaGet ##

example

    a = uluaGet(fhandle)

## uluaSet ##

example

    uluaSet(df_hg, 29.88)

## uluaQmdevConfig ##

details info 

https://github.com/cpuwolf/Quickmadedevice/wiki/Qmdev-uluaQmdevConfig()

## iDataRef:New ##

it is similar with uluaFind, but it saved a copy of old/new data.

## iDataRef:Changed ##


for example

    if iDataRef:Changed() then
    end

## iDataRef:Update ##

update copy of old data

for example

    iDataRef:Update()

## ilua_is_acfpath_excluded ##

it excludes patternstr from aircraft file path

for example

    ilua_is_acfpath_excluded(patternstr)

## uluaAddToggleMenu ##

QmdevSimConnect 4.7 and above
Qmdev 6.6 and above

dynamically add menu from lua.

param1: menu English name
param2: menu Chinese name
param3: create a lua global variable, global variable name. value is 1 when the user checks the menu, value is 0 when the user unchecks the menu.

The user menu selection will be memorized

for example

    uluaAddToggleMenu("dis 737C gear/flap", "禁用737C起落架/襟翼", "g_dis_qmcp737c_pmdg737_gear_flap")
    if g_dis_qmcp737c_pmdg737_gear_flap == 0 then
    ...
    end


## builtin Global variables ##

 PLANE_ICAO

 PLANE_TAILNUMBER

 AIRCRAFT_FILENAME

 AIRCRAFT_PATH



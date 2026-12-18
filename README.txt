Gentle Join - UNTESTED source code (needs a PC with JDK 25).
1. Easiest: generate a blank 26.3 Fabric project at https://fabricmc.net/develop
   then copy GentleJoin.java and fabric.mod.json into it.
2. Run: ./gradlew build   -> jar is in build/libs/
3. Put the jar in your mods folder.
Tune START_DISTANCE, DELAY_TICKS, STEP_TICKS at the top of GentleJoin.java.

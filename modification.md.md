# Mizuka Modification

The application supports built‑in modding.

## How the player loads a mod

It scans the `mods` folder inside `res` and looks for the class that implements the `AudioMod` interface from the library `ebanina-mod-api`.

## How to implement a mod

1. Create a project.  
2. Add Mizuka and its dependencies to the project (if need).  
3. Implement the `AudioMod` interface from the jar (audio-mod-api).  
4. Package the mod into a JAR without dependencies.

---

<div class="note">

**Version:** 1.0.0  |  **Author:** Rediska4445

</div>
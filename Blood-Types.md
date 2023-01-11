**Block Type:**

**This can be Changed within the configuration to ANY block within Minecraft.**

**Make sure to use CAPITAL letters when changing block type otherwise minecraft wont read the String value.**

**Example:**

**BlockType: REDSTONE_BLOCK**

**Or**

**BlockType: OBSIDIAN**

**The player has two options for blood effects, changed within the config there is an option under the Player section.**

**This can be changed to either BLOCK or PARTICLE (Case sensitive).**

**This will determin if you see PARTICLE's or BLOCK particles when damaging a player.**

**Example:**

**Player:**

   **Enabled: true**

   **BloodEffect: BLOCK**

   **BloodParticle:**

      Type: FLAME

      Velocity: 0.005

      Amount: 100

   **BloodType: REDSTONE_BLOCK**

**Type can be ANY Minecraft particle.**

**Velocity is the speed in which particles travel.**

**Amount is the amount of particles that spawn from the affected player.**
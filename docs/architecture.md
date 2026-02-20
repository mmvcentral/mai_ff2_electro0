# System Architecture Analysis

This document describes the fight mode architecture, skills, and animations for Ultimate Mai Shiranui FF2.

---

## 1. Character Fight Mode Architecture

### 1.1 Core Data

- **Life:** 1000  
- **Power:** 3000  
- **Attack/Defence:** 100  
- **Air juggle:** 15  
- **Variables:** Var(0) = Roll, Var(33) = Interpol Mode, Var(59) = AI  

### 1.2 State Types

- **S** — Standing  
- **C** — Crouching  
- **A** — Airborne  
- **L** — Lying down  

### 1.3 Movement System

- **Walk:** Forward 2.7, Backward -2.1  
- **Run:** Forward 4, Hop back -4 / -3.7  
- **Jump:** Neutral 0/-9.2, Forward 3.2/-9.2, Back -3.2/-9.2  
- **Air jump:** Not enabled (airjump.num = 0)  
- **Recovery:** Ground and air recovery states (5200, 5201, 5210)  

### 1.4 Common States (common1.cns)

Shared with MUGEN 1.0 standard: Stand (0), Crouch (10–13), Walk (20–21), Jump (40–52), Run (100), Hop back (105), Guard (120–155), Get-hit (5000–5210), Lose (170), Continue (5500), Init (5900).

---

## 2. Normal Attacks

### 2.1 Standing Normals

| State | Name | Anim | Notes |
|-------|------|------|-------|
| 200 | Stand Light Punch | 200 | Chain starter |
| 205 | Close Light Punch | 205 | Close range |
| 210 | Stand Medium Punch | 210 | |
| 220 | Stand Strong Punch | 220 | |
| 225 | Close Strong Punch | 225 | |
| 226 | Close Stand Strong Punch | 226 | |
| 230 | Stand Light Kick | 230 | |
| 240 | Stand Medium Kick | 240 | |
| 250 | Stand Strong Kick | 250 | |
| 280 | Close Strong Kick | 280 | |

### 2.2 Crouching Normals

| State | Name | Anim |
|-------|------|------|
| 400 | Crouch Light Punch | 400 |
| 410 | Crouch Medium Punch | 410 |
| 420 | Crouch Strong Punch | 420 |
| 430 | Crouch Light Kick | 430 |
| 440 | Crouch Medium Kick | 440 |
| 450 | Crouch Strong Kick | 450 |

### 2.3 Jump Normals

| State | Name | Anim |
|-------|------|------|
| 600 | Jump Light Punch | 600 |
| 610 | Jump Medium Punch | 610 |
| 620 | Jump Strong Punch | 620 |
| 630 | Jump Light Kick | 630 |
| 640 | Jump Medium Kick | 640 |
| 650 | Jump Strong Kick | 650 |

---

## 3. Special Moves

### 3.1 Fan Toss (Kachōsen)

- **States:** 1000, 1001, 1002 (Light/Medium/Strong)  
- **Command:** D, DF, F + X/Y/Z  
- **Projectile:** ID 1000  
- **Counter:** Opponent projectiles, anti-air  

### 3.2 Fire Kick (Ryūenbu)

- **States:** 1200, 1201, 1202  
- **Command:** F, D, DF + A/B/C  
- **Type:** Ground fire kick  

### 3.3 Fire Burst (Hissatsu Shinobi Bachi)

- **States:** 1100, 1101  
- **Command:** B, D, DB + A/B/C  
- **Type:** Backward fire burst  

### 3.4 Elbow (Musasabi no Mai)

- **States:** 1300, 1301, 1302  
- **Command:** B, DB, D, DF, F + X/Y/Z  
- **Type:** Rush elbow  

### 3.5 Fire Sash (Musasabi no Mai variant)

- **State:** 1400  
- **Command:** D, DB, B + X/Y/Z  
- **Type:** Sash attack  

### 3.6 Dive (Chou Hissatsu Shinobi Bachi)

- **States:** 1500, 1501, 1502  
- **Command:** F, DF, D + X/Y/Z (air only)  
- **Type:** Air dive kick  

### 3.7 Wall Jump

- **States:** 1600, 1601  
- **Trigger:** Near back edge, airborne  

---

## 4. Hyper Moves

### 4.1 Hyper Elbow

- **State:** 3000–3003  
- **Command:** B, DB, D, DF, F + X+Y / Y+Z / X+Z  
- **Power:** 1000  

### 4.2 Hyper Flame Spin

- **States:** 3100–3102  
- **Command:** F, DF, F + X+Y / Y+Z / X+Z (air)  
- **Power:** 1000  

### 4.3 Hyper Fan Toss

- **States:** 3200–3202  
- **Command:** D, DF, F + X+Y / Y+Z / X+Z  
- **Power:** 1000  

---

## 5. Throws

### 5.1 Leg Slam (Karate Toss)

- **State:** 800  
- **Command:** F+C or B+C (close)  
- **Condition:** Standing/crouching opponent  

### 5.2 Air Toss

- **State:** 880  
- **Command:** F+Z (air, close)  
- **Condition:** Opponent in air, close  

---

## 6. Utility States

### 6.1 Roll / Recovery Roll

- **State:** 9000, 9020  
- **Command:** D, DF, F + A/B/C/X/Y/Z  
- **Var(0):** Roll flag  

### 6.2 Super Jump

- **State:** 77337733  
- **Command:** D, U  

### 6.3 Move List

- **State:** 9051  
- **Command:** Start  

---

## 7. Animations and Counter Parties

### 7.1 Animation Structure (AIR file)

- **0–6:** Idle, turn, crouch turn  
- **10–12:** Stand↔crouch  
- **20–21:** Walk fwd/back  
- **40–47:** Jump start, air, land  
- **100:** Run (with dash trail)  
- **107:** Hop back  
- **120–155:** Guard  
- **170–192:** Win, intro  
- **200–650:** Normals  
- **800–892:** Throws  
- **1000–1601:** Specials  
- **3000–3202:** Hypers  
- **5000–5210:** Get-hit (common1)  

### 7.2 Hit Detection (Clsn2)

- Each animation defines Clsn2 (hurtbox) and Clsn1 (hitbox) where applicable.  
- HitDefs use `sparkno`, `guard.sparkno`, `hitsound`, `guardsound`.  
- Counter-hit behavior via `animtype` (light/medium/hard/back/up/diagup).  

### 7.3 Projectiles

- **Fan (1000):** Projectile ID 1000, limited by `NumProjID(1000) = 0`.  
- **Hyper Fan (3200):** Multi-fan projectile.  

---

## 8. AI System

### 8.1 AI Activation

- **Var(59) = 1:** AI on (CPU1–CPU63 commands)  
- **Var(59) = 0:** Human control  

### 8.2 AI Behaviors

- Guard (stand/crouch/air)  
- Run, hop back, walk back, crouch  
- Wall jump  
- Throws (Leg Slam, Air Toss)  
- Normals (all ranges)  
- Specials (Fan Toss, Fire Kick, Fire Sash, Fire Burst, Elbow, Dive)  
- Hypers (Hyper Elbow, Hyper Fan Toss, Hyper Flame Spin)  
- Super jump  

### 8.3 AI Triggers

- Distance-based (`p2bodydist X`, `p2bodydist Y`)  
- State-based (`p2statetype`, `p2movetype`)  
- Random (`random < N`)  
- Power (`Power >= 1000` for hypers)  

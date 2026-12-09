# Human Body Posing Software Comparison for Ergonomics & Interaction Design

| Software | Link | Cost | Open Source | Complexity & Fit |
|----------|------|------|-------------|------------------|
| **MakeHuman** | [github.com/makehumancommunity/makehuman](https://github.com/makehumancommunity/makehuman) | Free | ✓ Yes | **Low-Medium** — Focused specifically on parametric human body creation. Minimal extraneous features. Exports to FBX, STL, OBJ, DAE, Collada. Latest: v1.3.0 |
| **Blender** | [blender.org](https://www.blender.org) | Free | ✓ Yes | **High** — Full 3D suite with extensive features beyond this use case. Rigify rigging add-on (built-in). Exports FBX & STL. Best if you need advanced modeling, but steeper learning curve. |
| **MPFB (MakeHuman for Blender)** | [extensions.blender.org/add-ons/mpfb](https://extensions.blender.org/add-ons/mpfb/) | Free | ✓ Yes | **Low-Medium** — Parametric human creation within Blender. Avoids MakeHuman's separate app. Exports via Blender (FBX, STL). Version: 2.0.12+ (Oct 2025) |
| **Poser 14** | [posersoftware.com](https://www.posersoftware.com) | $175 (full license) / $99.95 (upgrade) | No | **Medium** — Specialized for 3D human figures & animation. Pre-rigged characters available. Exports FBX & OBJ (convert to STL external tools). 21-day free trial. No confirmed EDU discount. |
| **Daz 3D Studio** | [daz3d.com](https://www.daz3d.com) | Free (base) + optional memberships ($8.99–$19.95/month) | No | **Medium** — Strong library of pre-rigged characters. Many entertainment/gaming assets included. Exports FBX confirmed; STL support unclear. No confirmed EDU discount. |
| **Character Creator 5 (Reallusion)** | [reallusion.com/character-creator](https://www.reallusion.com/character-creator/) | $299 (Standard) / $479 (Deluxe) | No | **Medium** — Auto-rigging, game-ready exports. FBX & OBJ export confirmed; **STL not supported**. 30-day free trial. No confirmed EDU discount. |

---

## Key Findings

### Best for This Use Case
1. **MakeHuman** — Strongest fit: free, open-source, parametric body control, STL + FBX export, minimal bloat.
2. **Blender + Rigify** — If you need advanced modeling and rigging control; free but steeper learning curve.
3. **MPFB** — Splits the difference: MakeHuman's simplicity in Blender's ecosystem.

### Export Format Checklist
- **STL export** ✓: MakeHuman, Blender, MPFB  
- **FBX export** ✓: All listed (MakeHuman, Blender, MPFB, Poser, Daz, Character Creator)  
- **Both STL + FBX** ✓: MakeHuman, Blender, MPFB (best for 3D printing + animation workflows)

### Open Source (Preferred)
✓ MakeHuman, Blender, MPFB — All free and community-driven.

### Educational Discounts
No clear EDU pricing found for Poser, Daz, or Character Creator. Blender/MakeHuman/MPFB are free for all users including students.

---

## Notes

- **Kinematics**: All options support inverse kinematics (IK) for posing via their rigging systems.
- **Body Type Variety**: Highest parametric control in MakeHuman & MPFB (body shape sliders). Pre-rigged character libraries in Poser & Daz.
- **Ergonomics Workflow**: MakeHuman's parametric interface is fastest for iterating body types; Blender offers most control for custom morphs & analysis.


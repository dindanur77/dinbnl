# dinbnl
### Thriller Film Production & Post-Production Dataset

This repository contains an expanded, example dataset modeling the typical
workflow of a **thriller film** from production through post-production.

Useful for:
- Film analytics
- Machine learning datasets
- Media pipeline demos
- Training editors/VFX/sound teams
- Sample data for academic or technical projects

---

## 📂 Repository Structure

---

## 🎬 Production Data

### **shooting_schedule.csv**  
Tracks scene-by-scene filming logistics.

| Field | Description |
|-------|-------------|
| scene_id | Scene number |
| shoot_date | Scheduled date |
| location | Filming place |
| cast_required | Actors present |
| notes | Technical notes |

---

## 🎭 Cast Data

**cast_list.json** includes:
- Characters  
- Actors  
- Role type (Lead, Supporting, Antagonist, Minor)

---

## 🗺️ Location Data

**locations.csv** covers:
- Urban sites  
- Indoor derelict sets  
- Subterranean tunnels  
- Ambient considerations  
- Permit requirements  
  Inclusively 
---

## 🎞️ Post-Production

### 📝 editing_log.json
Track of editor sessions:
- Scenes modified  
- Notes  
- Workflow changes  

### 🎨 vfx_breakdown.csv
Full breakdown of VFX shots:
- Vendor  
- Shot type  
- Completion status  

### 🔊 sound_design_notes.md
Scene-by-scene ambient, foley, and tension cues.

---

## 🧰 Scripts

### parse_data.py  
Simple helper for loading dataset components.

---

## 📜 License
MIT License (you may change this).

---

## ✨ Contributions
Pull requests welcome.


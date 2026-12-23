```rust
//! Aritra Sanyal — Jaipur, Rajasthan
//! Veni | Vidi | Vici

pub struct Developer {
    pub name: &'static str,
    pub status: &'static str,
    pub focus: &'static [&'static str],
    pub learning: &'static [&'static str],
    pub environment: &'static [&'static str],
}

pub const ARITRA: Developer = Developer {
    name: "Aritra Sanyal",
    status: "B.Tech Final Year · Flutter Developer",
    focus: &["Cross-platform Mobile (Flutter)", "DartFrog + Supabase", "ML/AI"],
    learning: &["Flutter Rendering Pipeline", "Rust"],
    environment: &["Neovim (Lua)", "Ghostty", "AeroSpace", "Sketchybar", "GNU Stow"],
};

pub fn stack() -> Stack {
    Stack {
        mobile: &["Flutter", "Dart", "Firebase", "Android (Kotlin/Java)", "Swift"],
        backend: &["DartFrog", "Supabase", "SQLite", "MongoDB"],
        systems: &["Rust", "Ratatui", "C", "Shell"],
        ml_ai: &["Python", "PyTorch", "Hugging Face"],
    }
}

pub fn contact() -> Contact {
    Contact {
        portfolio: "https://aritrasanyalportfolio.vercel.app/",
        linkedin:  "https://www.linkedin.com/in/aritra-sanyal-08263b214/",
        email:     "aritra.sanyal.official@gmail.com",
    }
}
```

<p align="left">
  <a href="https://aritrasanyalportfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Visit-0F172A?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/aritra-sanyal-08263b214/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square" alt="LinkedIn" /></a>
  <a href="mailto:aritra.sanyal.official@gmail.com"><img src="https://img.shields.io/badge/Email-Message-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

### `// selected_builds`

| Module | Type | Description |
| :--- | :--- | :--- |
| **[`mesure_app`](https://github.com/AritraSanyal/mesure_app)** | `app` · Flutter | Camera-based PPG vitals monitoring (HR, estimated BP, SpO2) built for individuals with cognitive impairment. |
| **[`adb-bridge`](https://github.com/AritraSanyal/adb-bridge)** | `bin` · Rust | Experimental VPN / USB tethering engine intercepting raw IP packets via a TUN interface and forwarding over ADB. |
| **[`imgtxtgen`](https://github.com/AritraSanyal/imgtxtgen)** | `app` · Flutter | Ad generator using the Claude API to create copy, hashtags, and image prompts from user inputs. |
| **[`rusty_todo`](https://github.com/AritraSanyal/rusty_todo)** | `tui` · Rust | Keyboard-driven terminal task manager built with Ratatui. |
| **[`UTCE-Bridge`](https://github.com/AritraSanyal/UTCE-Bridge)** | `tui` · Rust | Terminal UI client for UTCE. |
| **[`sync_my_list`](https://github.com/AritraSanyal/sync_my_list)** | `app` · Flutter / Rust | Shared roommate todo lists, alongside [`syncMyList`](https://github.com/AritraSanyal/syncMyList) in Rust. |
| **[`dotfiles`](https://github.com/AritraSanyal/dotfiles)** | `cfg` · Lua / Stow | Reproducible macOS config — Neovim, zsh, Ghostty, Sketchybar, Starship, and AeroSpace. |

---

### `// wakatime_metrics`

<!--START_SECTION:waka-->

```txt
Markdown    3 hrs 47 mins         ████████▒░░░░░░░░░░░░░░░░   32.88 %
Lua         3 hrs 3 mins          ██████▓░░░░░░░░░░░░░░░░░░   26.47 %
Python      55 mins               ██░░░░░░░░░░░░░░░░░░░░░░░   08.07 %
sh          49 mins               █▓░░░░░░░░░░░░░░░░░░░░░░░   07.14 %
TOML        43 mins               █▓░░░░░░░░░░░░░░░░░░░░░░░   06.31 %
```

<!--END_SECTION:waka-->

<p align="left">
  <img src="https://wakatime.com/share/@AritraSanyal/f22aaa4e-d24d-4e26-80ab-67fdd9798dbe.svg" alt="WakaTime coding activity heatmap" width="88%" />
</p>

<p align="left">
  <img src="https://wakatime.com/share/@AritraSanyal/9300e41b-2d6f-41ae-b000-a7b90609297e.svg" alt="WakaTime all-time languages chart" width="66%" />
</p>

---

<sub>`// open to Flutter, DartFrog/Supabase, and Rust collaborations.`</sub>

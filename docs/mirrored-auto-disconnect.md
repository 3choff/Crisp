# Mirrored built-in auto-disconnect

Auto-Disconnect Built-in accepts an online built-in panel mirrored to an active physical external, or an online external mirrored to the active built-in. It no longer requires both panels to appear separately in CGGetActiveDisplayList, which omits mirror followers. Extended displays continue to work.

The same mirror-aware check is used by the serialized disconnect safety guard and records a mirrored external as a companion for the parked disconnect. The existing port/phantom filtering, four-second dock settling delay, last-screen protection, and disconnected-record blackout recovery remain in place. Unplugging the last usable external follows Crisp’s existing automatic reconnect path; this is a temporary recovery rather than a manual reconnect, so docking can disable the panel again.

Regression cases cover both mirror directions, extended mode, inactive/stale sources, virtual displays, placeholders, dead ports and undock. Hardware testing must confirm disconnect/reconnect on the actual LG and other monitors, plus sleep/wake. This branch is based on feature/image-saturation and does not change that feature’s upstream PR.

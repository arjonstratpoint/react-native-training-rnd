# Pattern — M02 audit seams and trainer-question checklist items

Discovered while validating the M02 guide. Applies to every module that writes a lock-in audit and
every checklist item that was originally phrased as a question for the trainer.

## An exit plan must point at code that exists

If the guide, an audit row, or the worked write-up names a seam (`src/storage/profileStorage.js`,
`<AppIcon />`, `useAppInsets()`), the walkthrough must **create that seam with exact commands** and
the sample component must import it. Otherwise the worked write-up claims a refactor the learner
never performed, and VALIDATE's "no block assumes state a previous block did not create" check fails.

M02 originally called AsyncStorage directly inside `App.tsx` while the audit and write-up both said
"all calls live behind `src/storage/profileStorage.js`". The fix is to teach the adapter as its own
step:

```bash
mkdir -p src/storage
cat > src/storage/profileStorage.js << 'EOF'
import AsyncStorage from '@react-native-async-storage/async-storage';
...
EOF
```

…then have the entry component import the adapter instead of AsyncStorage. Check the seam in the
guide (a **Check:** line) so the learner proves the file exists before relying on the exit plan.

## Trainer questions embedded in checklist items

When a `tasks.md` item *is* the trainer question ("Ask your trainer for the filled-in example row…"),
ticking it with evidence is not enough: the item still instructs the learner to ask. Replace the
item's wording with the recorded `D-###` answer, keep its checkbox position and item count, and put
the decision ID in the evidence note. That is a mandated substitution under the decision gate, not a
"silently reworded item" — say so in VALIDATE so the structure check does not flag it.

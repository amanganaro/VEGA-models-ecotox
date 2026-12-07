# Changelog

History of the Verhaar scheme model (Toxtree), `InSilico:VegaModels-VerhaarToxtree`. Each model module of this
repository keeps its own changelog, since each one carries its own version. The history starts with 1.1.1: the
changes of the earlier versions were not recorded.

## 1.1.1 - 2026-12-07

Built on InSilico Core 1.4.2, which carries CDK 2.14.1 instead of 2.3, and on ToxTreeRules 1.0.1.

- **One molecule of the regression dataset changes class.** Cephalexin (CUR-184,
  `CC1=C(N2C(SC1)C(NC(=O)C(N)c1ccccc1)C2=O)C(O)=O`) goes from "Class 5 (Not possible to classify according to
  these rules)" to "Class 3 (unspecific reactivity)". CDK 2.14.1 corrected the SMARTS of the C-terminal amino acid
  correction of `XLogPDescriptor`, which no longer matches a residue whose nitrogen is acylated: its logP goes
  from -2.192 to -0.026, which puts it inside the 0 to 6 window of Verhaar rule 0.2. The rules are unchanged; what
  changed is the logP they are asked about.
- **Fullerene C60 (CUR-366) is now classified** instead of failing: CDK 2.14.1 parses and normalizes it, where 2.3
  rejected it. It comes out as Class 5 with status `OK_AD_MISSING`.
- Regression reference regenerated for the two changes above.

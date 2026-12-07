# Third-Party Notices

Konnect-EDA incorporates data, algorithms, and code ported from the following
projects. Konnect-EDA itself is commercial, closed-source software owned by
Orchis.ai LLC (see LICENSE); the notices below travel with every distribution
of Konnect-EDA.

## topola_specctra

Konnect uses the `topola_specctra` parser, data model, and serializer from the
[Topola project](https://codeberg.org/topola/topola) to validate and emit
Specctra DSN syntax. Copyright 2024 Topola contributors; used under the MIT
license. The MIT permission grant and warranty disclaimer reproduced below
apply to this dependency. Konnect builds a copy of version 0.1.0 with one
modification, adding the boundary's `clearance_class`; the modified copy is in
`vendor/topola_specctra`, which describes the change.

## kicad-mcp-pro

Portions of Konnect — including the JLCPCB pick-and-place rotation
correction table (itself community-derived; see also yaqwsx/jlcparts and the
KiCad forum), placement scoring weights and heuristics, engineering
calculator formulas and their reference test vectors, and the release-gate
status lattice — are ported from or based on kicad-mcp-pro by Osman Aslan
(https://github.com/oaslananka/kicad-mcp-pro), used under the MIT license:

```
MIT License

Copyright (c) 2026 Osman Aslan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

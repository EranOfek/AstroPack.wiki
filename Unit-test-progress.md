# Unit Test Progress


This page provides a complete summary of all existing unit tests within the `AstroPack/matlab/` directory. Additionally, it tracks the progress of migrating and organizing unit tests into the new `AstroPack/test/` directory, ensuring a centralized and standardized structure for testing.

The goal is to have full test coverage across all packages, functions, and classes in AstroPack, while maintaining clarity on the migration and validation status of each test.

## Total Number of Tests
**263**

---

## Tests Per Package (Status: Pending)

| Package Name  | Test Count | Status   |
|---------------|------------|----------|
| ImUtil        | 1          | Pending  |
| VO            | 2          | Pending  |
| astro         | 14         | Pending  |
| celestial     | 22         | Pending  |
| db            | 27         | Pending  |
| imProc        | 18         | Pending  |
| imUtil        | 22         | Pending  |
| io            | 10         | Pending  |
| manuals       | 1          | Pending  |
| mex           | 6          | Pending  |
| pipeline      | 5          | Pending  |
| plot          | 1          | Pending  |
| telescope     | 3          | Pending  |
| timeSeries    | 1          | Pending  |
| tools         | 31         | Pending  |
| ultrasat      | 1          | Pending  |
| www           | 1          | Pending  |
| yaml          | 3          | Pending  |

---

## Tests Per Class (Status: Pending)

| Class Name          | Test Count | Status   |
|---------------------|------------|----------|
| AstroAngle          | 1          | Pending  |
| AstroCatalog        | 1          | Pending  |
| AstroCube           | 1          | Pending  |
| AstroDb             | 4          | Pending  |
| AstroDiff           | 1          | Pending  |
| AstroHeader         | 1          | Pending  |
| AstroImage          | 3          | Pending  |
| AstroPSF            | 1          | Pending  |
| AstroSpec           | 1          | Pending  |
| AstroStore          | 3          | Pending  |
| AstroTable          | 1          | Pending  |
| AstroTransient      | 1          | Pending  |
| AstroTransmission   | 1          | Pending  |
| AstroWCS            | 1          | Pending  |
| AstroZOGY           | 1          | Pending  |
| BackImage           | 1          | Pending  |
| Base                | 1          | Pending  |
| BitDictionary       | 1          | Pending  |
| CalibImages         | 1          | Pending  |
| Component           | 1          | Pending  |
| ComponentMap        | 1          | Pending  |
| Configuration       | 1          | Pending  |
| Cosmology           | 1          | Pending  |
| CubeComponent       | 1          | Pending  |
| DS9_new             | 1          | Pending  |
| DS9analysis         | 1          | Pending  |
| Db                  | 1          | Pending  |
| DbConnection        | 1          | Pending  |
| DbDriver            | 1          | Pending  |
| DbQuery             | 3          | Pending  |
| DbRecord            | 1          | Pending  |
| DemonLAST           | 1          | Pending  |
| Dictionary          | 1          | Pending  |
| Exception           | 1          | Pending  |
| ExpImage            | 1          | Pending  |
| FITS                | 1          | Pending  |
| FileManager         | 1          | Pending  |
| FileMap             | 1          | Pending  |
| FileNames           | 1          | Pending  |
| FileProcessor       | 1          | Pending  |
| HDF5                | 1          | Pending  |
| HandleBase          | 1          | Pending  |
| HandleComponent     | 1          | Pending  |
| INPOP               | 1          | Pending  |
| ImageComponent      | 1          | Pending  |
| ImageIO             | 1          | Pending  |
| ImagePath           | 1          | Pending  |
| ImagePathDb         | 1          | Pending  |
| ImageProc           | 1          | Pending  |
| IncomingAlertsDb    | 1          | Pending  |
| Installer           | 1          | Pending  |
| InterpLC            | 1          | Pending  |
| KDTreeCoo           | 2          | Pending  |
| LogFile             | 1          | Pending  |
| MaskImage           | 1          | Pending  |
| MatchedSources      | 1          | Pending  |
| MovingSource        | 1          | Pending  |
| MsgLogger           | 1          | Pending  |
| OrbitalEl           | 1          | Pending  |
| PasswordsManager    | 1          | Pending  |
| PhotonsList         | 1          | Pending  |
| PlannerBackend      | 1          | Pending  |
| PlannerDb           | 1          | Pending  |
| Rect                | 1          | Pending  |
| SciImage            | 1          | Pending  |
| Targets             | 1          | Pending  |
| Tran2D              | 2          | Pending  |
| UltrasatPerf        | 1          | Pending  |
| UltrasatPerf2GUI    | 1          | Pending  |
| VarImage            | 1          | Pending  |
| constant            | 1          | Pending  |
| convert             | 1          | Pending  |
| ds9                 | 1          | Pending  |
| mpDB                | 1          | Pending  |

---

## Status Definitions


- **Pending**: The unit test has not yet been copied to the `AstroPack/test/` directory and requires attention.
- **Transferred**: The unit test has been copied to `AstroPack/test/` but may need further integration or verification.
- **Needs Review**: The unit test exists in `AstroPack/test/` but needs refinement, debugging, or proper validation.
- **Completed**: The unit test has been copied, verified, and is fully functional.

## Instructions for Updating

1. Update the **Status** column as you progress with migrating and validating unit tests.
2. Use the **Transferred**, **Needs Review**, or **Completed** statuses as applicable.
3. Regularly update this page to reflect progress.

---

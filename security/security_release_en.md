
## Network Security Quality Requirements for Release

To ensure the network security quality of a release, it is recommended to complete the following security-related checks before release (these requirements apply to external projects seeking admission to the community)

**Table of Contents**

+ [Pass Virus Scanning](#pass-virus-scanning)
+ [Pass Vulnerability Scanning](#pass-vulnerability-scanning)
+ [Pass Secure Coding Scanning](#pass-secure-coding-scanning)
+ [Pass Secure Compilation Options Scanning](#pass-secure-compilation-options-scanning)
+ [Pass Security Test Baseline Verification](#pass-security-test-baseline-verification)
+ [Pass Open Source Fragment Citation Scanning](#pass-open-source-fragment-citation-scanning)
+ [Pass Open Source Software License Compliance Check](#pass-open-source-software-license-compliance-check)
+ [Pass Open Source Component Scanning](#pass-open-source-component-scanning)


### Pass Virus Scanning

**[Purpose]**

Ensure that release artifacts are free of viruses.

**[Pass Criteria]**

The virus scanning results must contain no suspected virus alerts. If there are suspected virus alerts, cleanup must be completed or the alerts must be clarified as false positives.

**[Check Artifacts]**
Virus scanning report and any possible clarification documents

**[Provider]**

Test Team

(If there are suspected virus alerts in the scan results, the development team is responsible for resolving the issues or clarifying false positives.)

**[Checker]**

Security Committee



### **Pass Vulnerability Scanning**

**[Purpose]**

Ensure that all vulnerabilities in the released version have been fixed.

**[Pass Criteria]**

1. All vulnerabilities that can be fixed must be fixed

2. Vulnerabilities that cannot be fixed must be reviewed and filed with the Security Committee (including CVE vulnerabilities for which no solution exists in the industry), and a reasonable workaround must be provided

3. If it is determined that a published CVE does not affect the code, a reasonable explanation must be provided and filed with the Security Committee; once the filing is approved, no modification is required

**[Check Artifacts]**
Vulnerability list, with all vulnerabilities in fixed or filed status

**[Provider]**

Test Team

(If the scan results show unfixed vulnerabilities, the development team needs to fix them or explain why they cannot be fixed and file with the Security Committee.)

**[Checker]**

Security Committee



### **Pass Secure Coding Scanning**

**[Purpose]**

Ensure that the released source code complies with secure coding requirements

**[Pass Criteria]**

No secure coding issues remain in the scan results; for any non-compliant items, a reasonable explanation must be provided and reviewed by the Security Committee

**[Check Artifacts]**
Secure coding scan results

**[Provider]**

Development Team

**[Checker]**

Security Committee

(The coding standard check toolchain is already embedded in the repository: .clang-format for unified formatting, scripts/check_clang_format.sh for gate checks, and -Werror -Wall strict warnings in the main build)



### **Pass Secure Compilation Options Scanning**

**[Purpose]**

Apply secure compilation options to reduce security risks

**[Pass Criteria]**

1. All secure compilation options in the "required" category have been implemented in the scan results; "recommended" options are not mandatory.

2. Items deemed unsuitable for modification must be reviewed and filed with the Security Committee

**[Check Artifacts]**
Secure compilation options scan report and any possible filing information

**[Provider]**

Test Team

(If the scan results show unapplied secure compilation options, the development team needs to make modifications; for those evaluated as unsuitable for modification, prepare materials for review and filing with the Security Committee.)

**[Checker]**

Security Committee

(In the MindSpore build system, the above "required" options are already unconditionally enabled by default in cmake/options.cmake, CMakeLists.txt, and cmake/external_libs/*.cmake; no manual item-by-item confirmation is needed, and build logs can serve as supporting check artifacts.)



### Pass Security Test Baseline Verification

**[Purpose]**

Ensure that the security test baseline cases pass

**[Pass Criteria]**

All security test baseline cases pass execution

**[Check Artifacts]**
Test report conclusions

**[Provider]**

Test Team

**[Checker]**

Security Committee



### Pass Open Source Fragment Citation Scanning

**[Purpose]**

Ensure that the released source code contains no open source fragment citations

**[Pass Criteria]**

No open source fragment citation issues after confirmation of the open source fragment citation scan results

**[Check Artifacts]**
Open source fragment citation scan results and confirmation results

**[Provider]**

Test Team

**[Checker]**

Security Committee



### Pass Open Source Software License Compliance Check

**[Purpose]**

Ensure that all software in the release package has open source software usage declarations with correct content

**[Pass Criteria]**

The project's own License is correct and error-free, and it is also necessary to ensure that other introduced Licenses have no conflicts

**[Check Artifacts]**
Open source software usage declaration files

**[Provider]**

Development Team

**[Checker]**

Security Committee



### Pass Open Source Component Scanning

**[Purpose]**

Ensure that the open source components introduced in the release package are stable versions under long-term maintenance by the upstream community

**[Pass Criteria]**

Actively introduced open source components must be preferred versions and must not be versions no longer maintained by the official community

**[Check Artifacts]**
Open source component introduction list

**[Provider]**

Development Team

**[Checker]**

Security Committee

(MindSpore third-party components are uniformly managed through the third_party/ directory, with versions explicitly locked in cmake/external_libs/*.cmake, and localized security patches stored in third_party/patch/; scanning and version verification should be based on this directory.)

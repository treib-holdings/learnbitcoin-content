---
title: "Proprietary Mining Firmware"
searchTitle: "ASIC Mining Firmware: Stock, Custom and the Dev Fee"
searchDescription: "What the firmware on a Bitcoin mining machine does, how custom firmware differs from the maker's own, what a dev fee is, and the risks on record."
slug: proprietary-mining-firmware
draft: false
updated: "2026-12-21"
shortDefinition: "This glossary's label for custom (third-party) mining firmware: software that replaces the program a mining machine's maker installed, to change how it runs."
keyTakeaways:
  - "\"Proprietary mining firmware\" is this glossary's label; miners' own filings say custom, third-party or aftermarket firmware"
  - "Firmware is the software inside a mining machine: it sets which pool and account the work goes to and how hard the chips run"
  - "Custom firmware is paid for with a dev fee: one agreement filed with the SEC sets it at 2.80% of hash rate, taken directly from the machines"
  - "A maker's warranty can exclude damage from settings changed outside firmware it has authorized"
  - "Stock firmware has flaws on record too, among them remote shut-down code that one maker confirmed and removed in 2017"
sources:
  - { label: "cgminer (Con Kolivas) - README: 'a multi-threaded multi-pool FPGA and ASIC miner for bitcoin'; a pool is given with its address, a user name and a password; the code is licensed under the GPLv3, so 'the source to any modifications you make to this code MUST be provided by law if you distribute modified binaries'", url: "https://github.com/ckolivas/cgminer/blob/master/README" }
  - { label: "cgminer - ASIC-README: Antminer S1 and Avalon devices come 'with their own operating system and a preinstalled version of cgminer as part of the flash firmware'; options that set the chips' frequency, the fan speed and an overheat cut-off temperature; raising the frequency too far is having 'overclocked it too much'", url: "https://github.com/ckolivas/cgminer/blob/master/ASIC-README" }
  - { label: "cgminer - API-README: with --api-network the program 'will accept API requests from any network attached computer'; chosen addresses can be given 'privileged access to commands that modify cgminer'", url: "https://github.com/ckolivas/cgminer/blob/master/API-README" }
  - { label: "cgminer - NEWS: version 2.0.5 (September 27, 2011) added a --donation feature that 'sends a proportion of shares to author's account of choice, but is disabled by default'; version 2.2.2 (February 6, 2012) deprecated it as 'not heavily adopted'", url: "https://github.com/ckolivas/cgminer/blob/master/NEWS" }
  - { label: "LM Funding America, Inc. - Form 8-K filed with the SEC on June 27, 2022, Exhibit 10.2, a Compute North hosting order form: 'Stock Firmware Upgrades' and 'Performance Enhancing Firmware' ('Overclocking, Underclocking, Auto-tuning'); 'alternate or non-standard firmware may be subject to third-party fees', is used 'at Customer's sole risk' and 'may affect the Equipment's power consumption'", url: "https://www.sec.gov/Archives/edgar/data/1640384/000156459022024225/lmfa-ex102_89.htm" }
  - { label: "TeraWulf Inc. - Form 8-K filed with the SEC on April 2, 2024, Exhibit 99.1, production update for March 2024: the company 'implemented third-party firmware across a significant portion of our mining fleet, with initial results indicating a potential 10% efficiency improvement'", url: "https://www.sec.gov/Archives/edgar/data/1083301/000108330124000082/wulfmar24opsreport04-1x2.htm" }
  - { label: "Hut 8 Corp. - Form S-4, Amendment No. 7, filed with the SEC on November 7, 2023: USBTC 'developed purpose-built custom firmware with a set of rapid consumption adjustment and chip frequency modulating commands' so that its sites can take part in grid programs such as primary frequency response (a large file)", url: "https://www.sec.gov/Archives/edgar/data/1964789/000110465923115414/tm235928-38_s4a.htm" }
  - { label: "Abits Group Inc - Form 20-F filed with the SEC on April 30, 2025, Exhibit 4.1, a hosting agreement: machines are to arrive 'with the manufacturer's original firmware intact' and 'free from any known viruses or malware'; the parties may agree 'to run fleet management and/or aftermarket firmware'", url: "https://www.sec.gov/Archives/edgar/data/1864055/000164117225007826/ex4-1.htm" }
  - { label: "Bitzero Holdings Inc. - Form 40-F registration filed with the SEC on May 15, 2026, Exhibit 99.55, a Luxor Firmware Developer Fee Addendum Agreement signed February 28 and 29, 2024: 'As Developer fees, Client agrees to pay Luxor a monthly fee equal to 2.80% of hashrate'; 'This fee is taken directly from ASICs connected to LuxOS'; a rebate 'based on average Client hashrate'", url: "https://www.sec.gov/Archives/edgar/data/2100457/000175392626000899/g085467_ex99-55.htm" }
  - { label: "Riot Platforms, Inc. - Form 8-K filed with the SEC on June 30, 2023, Exhibit 10.1, Master Purchase and Sale Agreement with MicroBT, effective June 23, 2023: the warranty does not cover 'Shortened Miner life or direct damage of servers caused by Riot by reason of modifying the operating parameters of the Miner (such as overclocking) except through firmware authorized by MicroBT'", url: "https://www.sec.gov/Archives/edgar/data/1167419/000155837023011660/riot-20230626xex10d1.htm" }
  - { label: "IREN Ltd - annual report on Form 10-K for the year ended June 30, 2025, filed with the SEC on August 28, 2025, risk factors: 'There is also the risk of potentially voiding mining hardware manufacturer warranties through use of custom firmware'; custom firmware may bring 'exposure to malicious activities, or unforeseen bugs'", url: "https://www.sec.gov/Archives/edgar/data/1878848/000187884825000063/iren-20250630.htm" }
  - { label: "Bitmain - Antminer Firmware Update, April 2017 (company blog, April 27, 2017; Wayback Machine copy): a feature meant 'to allow the owners of Antminer to remotely shut down their miners that may have been stolen or hijacked'; 'this feature was never completed'; 'It is a bug to leave the code there'; five models affected (S9, R4, T9, L3, L3+); 'MITM and DNS hijacks can exploit this bug'; new firmware 'removes this bug'", url: "https://web.archive.org/web/20170429035400/https://blog.bitmain.com/en/antminer-firmware-update-april-2017/" }
  - { label: "antbleed.com (April 2017; Wayback Machine copy of April 27, 2017) - the page that published the finding and named it Antbleed: the firmware 'checks-in with a central service randomly every 1 to 11 minutes'; the code 'can be seen in the source' on GitHub", url: "https://web.archive.org/web/20170427203002/http://www.antbleed.com/" }
  - { label: "Bitmain - Antminer Firmware Update, February 2019 (company blog, February 28, 2019; Wayback Machine copy): 'made aware by the open source community of a potential vulnerability relating to our firmware'; new firmware for the Antminer S15 and T15 'to fix this vulnerability'", url: "https://web.archive.org/web/20190228100453/https://blog.bitmain.com/en/antminer-firmware-update-february-2019/" }
  - { label: "NIST National Vulnerability Database - CVE-2018-11220 (published May 31, 2018): 'Bitmain Antminer D3, L3+, and S9 devices allow Remote Command Execution via the system restore function'", url: "https://nvd.nist.gov/vuln/detail/CVE-2018-11220" }
  - { label: "NIST National Vulnerability Database - CVE-2022-36604 (published September 1, 2022): 'An access control issue in Canaan Avalon ASIC Miner 2020.3.30 and below allows unauthenticated attackers to arbitrarily change user passwords'", url: "https://nvd.nist.gov/vuln/detail/CVE-2022-36604" }
  - { label: "NIST National Vulnerability Database - CVE-2025-27579 (published March 3, 2025): 'In Bitaxe ESP-Miner before 2.5.0 with AxeOS, one can use an /api/system CSRF attack to update the payout address (aka stratumUser) for a Bitaxe Bitcoin miner, or change the frequency and voltage settings'", url: "https://nvd.nist.gov/vuln/detail/CVE-2025-27579" }
  - { label: "ESP-Miner - readme of the project's own repository: 'esp-miner is open source ESP32 firmware for the Bitaxe'", url: "https://github.com/bitaxeorg/ESP-Miner/blob/master/readme.md" }
  - { label: "LearnBitcoin - Mining (rabbit hole): what the machines that run this firmware are doing", url: "https://www.learnbitcoin.com/rabbit-hole/mining" }
relatedTerms:
  - asic-application-specific-integrated-circuit
  - asicboost
  - mining-front-end
  - mining-pool
  - mining-software
  - mining-rig
  - hash-rate
liveWidget: ~
---

"Proprietary mining firmware" is this glossary's label for what miners call custom, third-party or aftermarket firmware: software that replaces the program a mining machine's maker installed, usually to change how fast its chips run and how much power they draw. Firmware is the software inside the machine. It fetches work from a [mining pool](/glossary/mining-pool), feeds it to the chips and sends back the results. "Proprietary" only means that the code is not published, which can be true of a maker's firmware and of a replacement alike.

## What firmware does

A mining machine is a small computer built around [ASIC](/glossary/asic-application-specific-integrated-circuit) chips. The documentation of cgminer, a free mining program, describes machines that come "with their own operating system and a preinstalled version of cgminer as part of the flash firmware".

cgminer's options show what such software controls: the pool it connects to and the user name it works under, the frequency the chips are clocked at, the fan speed, and the temperature at which the machine cuts out. It can also take commands from other computers on the network. Whoever controls the firmware therefore decides who is paid for the machine's work and how hard the hardware is pushed.

## Stock and custom firmware

Stock firmware is what the maker ships. Custom firmware comes from someone else and is installed in its place. A hosting contract filed in 2022 with the SEC, the US markets regulator, lists what the replacement is for: "Overclocking, Underclocking, Auto-tuning". Overclocking raises the chips' frequency for more [hash rate](/glossary/hash-rate), and underclocking lowers it. Either changes how much electricity the machine uses.

Mining companies have given their reasons in filings. One listed miner told investors in April 2024 that third-party firmware on much of its fleet showed "a potential 10% efficiency improvement" in initial results. Another wrote custom firmware so that its machines could raise or lower their power draw rapidly in response to the electricity grid. These are the companies' own accounts.

## Open and closed source

cgminer is licensed under the GPLv3, and its README spells out what follows: "the source to any modifications you make to this code MUST be provided by law if you distribute modified binaries". Anyone who ships firmware containing a modified cgminer owes its users that source code.

Published code can be read by outsiders, which is how the remote shut-down code described below came to light in 2017. Closed firmware, stock or custom, cannot be checked like this, and its users rely on the publisher's word.

## What is on record

- **Remote shut-down code in stock firmware.** On April 27, 2017, Bitmain confirmed that the firmware of five Antminer models contained code for shutting machines down remotely. Its statement described an anti-theft feature for owners that was "never completed", said "It is a bug to leave the code there", and acknowledged that someone tampering with a machine's network connection could exploit it. New firmware removed the code. The people who published the finding named it Antbleed.
- **Ordinary flaws.** Public vulnerability records (CVEs) list remote command execution on three Antminer models, the S9 among them (CVE-2018-11220), and a way to change passwords without logging in, in Canaan Avalon firmware up to version 2020.3.30 (CVE-2022-36604). In February 2019 Bitmain released new firmware for two more models after outside developers reported a vulnerability. Open-source firmware has flaws too: in ESP-Miner before version 2.5.0, a web attack could "update the payout address" or "change the frequency and voltage settings" (CVE-2025-27579).
- **Warranty.** A machine maker's supply contract with a US mining company, filed with the SEC in June 2023, leaves out of the warranty any shortened life or damage from "modifying the operating parameters of the Miner (such as overclocking)", unless it is done through firmware the maker has authorized. Another mining company's annual report, filed in August 2025, names "the risk of potentially voiding mining hardware manufacturer warranties through use of custom firmware".

## Questions people ask

### What is ASIC firmware?

The software stored in a mining machine. It connects the machine to a pool, hands work to the hashing chips, sets their speed and the fans, and reports the results.

### What is custom mining firmware?

Firmware written by someone other than the machine's maker and installed in place of the stock program. Mining companies' filings also call it third-party or aftermarket firmware. Its usual purpose is to overclock, underclock or automatically tune the chips.

### Is third-party firmware safe?

There is no single answer. Firmware controls where a machine's work is credited and how hard its chips run, so installing it means trusting whoever wrote it. One hosting contract says non-standard firmware is used "at Customer's sole risk", and a maker's warranty may not cover what it does to the machine. Stock firmware has had serious flaws of its own.

### What is a dev fee?

Short for developer fee: the price of custom firmware, charged as a share of the machine's hash rate. One developer's fee agreement, signed in February 2024 and later filed with the SEC, sets it at "2.80% of hashrate" and says the fee "is taken directly from" the machines running the firmware, with a rebate that depends on the customer's hash rate. An earlier, voluntary form of the idea appeared in cgminer in 2011: an option, off by default, that sent "a proportion of shares to author's account of choice".

[Mining](/rabbit-hole/mining) explains the work these machines do, and [Who Pays the Miners?](/rabbit-hole/who-pays-the-miners) follows the income a fee is taken from.

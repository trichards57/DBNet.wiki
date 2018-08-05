# Memory Map

This is the current memory allocation:

xxx | 0-99 | 100-199 | 200-299 | 300-399 | 400-499 | 500-599 | 600-699 | 700-799 | 800-899 | 900-999
--- | ---- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | -------
x00 | Empty | Empty | velup, vel | repro | sun | Empty | Empty | Empty | out1 | backshot
x01 | up | Empty | hit | mrepro | totalbots | eye1 | Empty | refup | out2 | aimshoot
x02 | dn | Empty | shflav | sexrepro | totalmyspecies | eye2 | Empty | refdn | out3 | Empty
x03 | sx | Empty | pain | fertilized | Empty | eye3 | Empty | refsx | out4 | Empty
x04 | dx | Empty | pleas | Empty | Empty | eye4 | Empty | refdx | out5 | Empty
x05 | aimdx, aimright | Empty | hitup | Empty | Empty | eye5 | Empty | refaimdx | out6 | Empty
x06 | aimsx, aimleft | Empty | hitdn | Empty | Empty | eye6 | Empty | refaimsx | out7 | Empty
x07 | shoot | Empty | hitdx | Empty | Empty | eye7 | Empty | refshoot | out8 | Empty
x08 | shootval | Empty | hitsx | Empty | Empty | eye8 | Empty | refeye | out9 | Empty
x09 | robage | Empty | shang | Empty | Empty | eye9 | Empty | refnrg | out10 | Empty
x10 | mass | Empty | shup | nrg | tout1 | eyef | Empty | refage | in1 | Empty
x11 | maxvel | Empty | shdn | body | tout2 | focuseye | Empty | refaim | in2 | Empty
x12 | timer | Empty | shdx | fdbody | tout3 | Empty | Empty | reftie | in3 | Empty
x13 | Empty | Empty | shsx | strbody | tout4 | Empty | Empty | refpoison | in4 | Empty
x14 | Empty | Empty | edge | setboy | tout5 | Empty | Empty | refvenom | in5 | Empty
x15 | Empty | Empty | fixed | rdboy | tout6 | Empty | Empty | refkills | in6 | Empty
x16 | Empty | Empty | fixpos | Empty | tout7 | Empty | Empty | Empty | in7 | Empty
x17 | Empty | Empty | depth, ypos | Empty | tout8 | Empty | Empty | Empty | in8 | Empty
x18 | aim | Empty | daytime | Empty | tout9 | Empty | Empty | Empty | in9 | Empty
x19 | setaim | Empty | xpos | Empty | tout10 | Empty | Empty | Empty | in10 | Empty
x20 | Empty | Empty | kills | Empty | tin1 | Empty | Empty | Empty | mkslime | chlr
x21 | Empty | Empty | hitang | Empty | tin2 | eye1dir | Empty | myup | slime | mkchlr
x22 | Empty | Empty | Empty | Empty | tin3 | eye2dir | Empty | mydn | mkshell | rmchlr
x23 | Empty | Empty | Empty | Empty | tin4 | eye3dir | Empty | mysx | shell | light, availability
x24 | Empty | Empty | Empty | Empty | tin5 | eye4dir | Empty | mydx | strvenom, mkvenom | sharechlr
x25 | Empty | Empty | Empty | Empty | tin6 | eye5dir | Empty | myaimdx | venom | Empty
x26 | Empty | Empty | Empty | Empty | tin7 | eye6dir | Empty | myaimsx | strpoison, mkpoison | Empty
x27 | Empty | Empty | Empty | Empty | tin8 | eye7dir | Empty | myshoot | poison | Empty
x28 | Empty | Empty | Empty | Empty | tin9 | eye8dir | Empty | myeye | waste | Empty
x29 | Empty | Empty | Empty | Empty | tin10 | eye9dir | Empty | myties | pwaste | Empty
x30 | Empty | Empty | Empty | tie | Empty | Empty | Empty | mypoison | sharenrg | Empty
x31 | Empty | Empty | Empty | stifftie | Empty | eye1width | Empty | myvenom | sharewaste | Empty
x32 | Empty | Empty | Empty | Empty | Empty | eye2width | Empty | Empty | shareshell | Empty
x33 | Empty | Empty | Empty | Empty | Empty | eye3width | Empty | Empty | shareslime | Empty
x34 | Empty | Empty | Empty | Empty | Empty | eye4width | Empty | Empty | ploc | Empty
x35 | Empty | Empty | Empty | mkvirus | Empty | eye5width | Empty | Empty | vloc | Empty
x36 | Empty | Empty | Empty | dnalen | Empty | eye6width | Empty | Empty | venval | Empty
x37 | Empty | Empty | Empty | vtimer | trefbody | eye7width | Empty | Empty | paralyzed | Empty
x38 | Empty | Empty | Empty | vshoot | trefxpos | eye8width | Empty | Empty | poisoned | Empty
x39 | Empty | Empty | Empty | genes | trefypos | eye9width | Empty | Empty | pval | Empty
x40 | Empty | Empty | Empty | delgene | trefvelmysx | Empty | Empty | Empty | Empty | Empty
x41 | Empty | Empty | Empty | thisgene | trefvelmydx | Empty | Empty | Empty | Empty | Empty
x42 | Empty | Empty | Empty | Empty | trefvelmydn | Empty | Empty | Empty | Empty | Empty
x43 | Empty | Empty | Empty | Empty | trefvelmyup | Empty | Empty | Empty | Empty | Empty
x44 | Empty | Empty | Empty | Empty | trefvelmyscalar | Empty | Empty | Empty | Empty | Empty
x45 | Empty | Empty | Empty | Empty | trefvelyoursx | Empty | Empty | Empty | Empty | Empty
x46 | Empty | Empty | Empty | Empty | trefvelyourdx | Empty | Empty | Empty | Empty | Empty
x47 | Empty | Empty | Empty | Empty | trefvelyourdn | Empty | Empty | Empty | Empty | Empty
x48 | Empty | Empty | Empty | Empty | trefvelyourup | Empty | Empty | Empty | Empty | Empty
x49 | Empty | Empty | Empty | Empty | trefshell | Empty | Empty | Empty | Empty | Empty
x50 | Empty | Empty | Empty | Empty | tieang | Empty | Empty | Empty | Empty | Empty
x51 | Empty | Empty | Empty | Empty | tielen | Empty | Empty | Empty | Empty | Empty
x52 | Empty | Empty | Empty | Empty | tieloc | Empty | Empty | Empty | Empty | Empty
x53 | Empty | Empty | Empty | Empty | tieval | Empty | Empty | Empty | Empty | Empty
x54 | Empty | Empty | Empty | Empty | tiepres | Empty | Empty | Empty | Empty | Empty
x55 | Empty | Empty | Empty | Empty | tienum | Empty | Empty | Empty | Empty | Empty
x56 | Empty | Empty | Empty | Empty | trefup | Empty | Empty | Empty | Empty | Empty
x57 | Empty | Empty | Empty | Empty | trefdn | Empty | Empty | Empty | Empty | Empty
x58 | Empty | Empty | Empty | Empty | trefsx | Empty | Empty | Empty | Empty | Empty
x59 | Empty | Empty | Empty | Empty | trefdx | Empty | Empty | Empty | Empty | Empty
x60 | Empty | Empty | Empty | Empty | trefaimdx | Empty | Empty | Empty | Empty | Empty
x61 | Empty | Empty | Empty | Empty | trefaimsx | Empty | Empty | Empty | Empty | Empty
x62 | Empty | Empty | Empty | Empty | trefshoot | Empty | Empty | Empty | Empty | Empty
x63 | Empty | Empty | Empty | Empty | trefeye | Empty | Empty | Empty | Empty | Empty
x64 | Empty | Empty | Empty | Empty | trefnrg | Empty | Empty | Empty | Empty | Empty
x65 | Empty | Empty | Empty | Empty | trefage | Empty | Empty | Empty | Empty | Empty
x66 | Empty | Empty | Empty | Empty | numties | Empty | Empty | Empty | Empty | Empty
x67 | Empty | Empty | Empty | Empty | deltie | Empty | Empty | Empty | Empty | Empty
x68 | Empty | Empty | Empty | Empty | fixang | Empty | Empty | Empty | Empty | Empty
x69 | Empty | Empty | Empty | Empty | fixlen | Empty | Empty | Empty | Empty | Empty
x70 | Empty | Empty | Empty | Empty | multi | Empty | Empty | Empty | Empty | Empty
x71 | Empty | Empty | Empty | Empty | readtie | Empty | Empty | Empty | Empty | Empty
x72 | Empty | Empty | Empty | Empty | Empty | Empty | Empty | Empty | Empty | Empty
x73 | Empty | Empty | Empty | Empty | memval | Empty | Empty | Empty | Empty | Empty
x74 | Empty | Empty | Empty | Empty | memloc | Empty | Empty | Empty | Empty | Empty
x75 | Empty | Empty | Empty | Empty | tmemval | Empty | Empty | Empty | Empty | Empty
x76 | Empty | Empty | Empty | Empty | tmemloc | Empty | Empty | Empty | Empty | Empty
x77 | Empty | Empty | Empty | Empty | reffixed | Empty | Empty | Empty | Empty | Empty
x78 | Empty | Empty | Empty | Empty | treffixed | Empty | Empty | Empty | Empty | Empty
x79 | Empty | Empty | Empty | Empty | trefaim | Empty | Empty | Empty | Empty | Empty
x80 | Empty | Empty | Empty | Empty | tieang1 | Empty | Empty | Empty | Empty | Empty
x81 | Empty | Empty | Empty | Empty | tieang2 | Empty | Empty | Empty | Empty | Empty
x82 | Empty | Empty | Empty | Empty | tieang3 | Empty | Empty | Empty | Empty | Empty
x83 | Empty | Empty | Empty | Empty | tieang4 | Empty | Empty | Empty | Empty | Empty
x84 | Empty | Empty | Empty | Empty | tielen1 | Empty | Empty | Empty | Empty | Empty
x85 | Empty | Empty | Empty | Empty | tielen2 | Empty | reftype | Empty | Empty | Empty
x86 | Empty | Empty | Empty | Empty | tielen3 | Empty | refmulti | Empty | Empty | Empty
x87 | Empty | Empty | Empty | Empty | tielen4 | Empty | refshell | Empty | Empty | Empty
x88 | Empty | Empty | Empty | Empty | Empty | Empty | refbody | Empty | Empty | Empty
x89 | Empty | Empty | Empty | Empty | Empty | Empty | refxpos | Empty | Empty | Empty
x90 | Empty | Empty | Empty | Empty | Empty | Empty | refypos | Empty | Empty | Empty
x91 | Empty | Empty | Empty | Empty | Empty | Empty | Empty | Empty | Empty | Empty
x92 | Empty | Empty | Empty | Empty | Empty | Empty | Empty | Empty | Empty | Empty
x93 | Empty | Empty | Empty | Empty | Empty | Empty | Empty | Empty | Empty | Empty
x94 | Empty | bodgain | Empty | Empty | Empty | Empty | Empty | Empty | Empty | Empty
x95 | Empty | bodloss | Empty | Empty | Empty | Empty | refvelscalar | Empty | Empty | Empty
x96 | Empty | velscalar | Empty | Empty | Empty | Empty | refvelsx | Empty | Empty | Empty
x97 | Empty | velsx | Empty | Empty | Empty | Empty | refveldx | Empty | Empty | Empty
x98 | Empty | veldx | Empty | Empty | Empty | Empty | refveldn | Empty | Empty | Empty
x99 | Empty | veldn | Empty | Empty | Empty | Empty | refvel, refvelup | Empty | Empty | Empty


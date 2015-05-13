### Jindigo
**Description:** An incremental dialog system process its input and output word-by-word instead of utterance-by-utterance. This allows, among other things, a more natural, rapid turn-taking.

**License:** 

Copyright 2009-2010 Gabriel Skantze.  
All Rights Reserved.  Use is subject to license terms.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions
are met:

1. Redistributions of source code must retain the above copyright
   notice, this list of conditions and the following disclaimer. 
2. Redistributions in binary form must reproduce the above copyright
   notice, this list of conditions and the following disclaimer in
   the documentation and/or other materials provided with the
   distribution.
3. Original authors' names are not deleted.
4. The authors' names are not used to endorse or promote products
   derived from this software without specific prior written
   permission.

**Language:** Java

**Last update:** 2013

**Documentation:** http://www.speech.kth.se/jindigo/javadoc/

**Url:** http://www.speech.kth.se/jindigo/

**Developers:** Department of Speech Music and Hearing, KTH.

### jVoiceXML
**Description:** A dialogue management platform aimed at managing telephone dialogues.  jVoiceXML is designed for creating audio dialogs that feature synthesized speech, digitized audio, recognition of spoken and DTMF key input, recording of spoken input, telephony, and mixed initiative conversations. It looks like the system is meant to run end to end (with ASR and TTS integrated into the platform) but apparently also offers an option to just run dialogue management with text input and output.  Grammars must be written to specify desired dialogue behavior.

**License:**  GNU Library or "Lesser" GPL (LGPL)

**Language:** Java

**Last update:** 2012

**Documentation:** http://jvoicexml.sourceforge.net/downloads.html

**Url:** http://jvoicexml.sourceforge.net/

**Developers:** http://jvoicexml.sourceforge.net/contact.html

_Patrick and Christine can present this on if no one objects???_

### RavenClaw
**Description:** a dialog management framework for task-oriented spoken dialog systems. RavenClaw enforces a clear separation between the domain-specific and the domain-independent aspects of the dialog control logic. Part of Olympus framework. It supports dialog error-handling, timing and turn-taking, as well as support for universal dialog mechanisms.

**License:** BSD-Based License

**Language:** C++, Perl

**Last update:** 2006

**Documentation:** https://www.cs.cmu.edu/~dbohus/ravenclaw-olympus/documentation.html

**Url:** https://www.cs.cmu.edu/~dbohus/ravenclaw-olympus/index-dan.html

**Developer:** Carnegie Mellon University



### TRINDIKIT
**Description:** a toolkit for building and experimenting with dialogue move engines and information states.
Features: We use the term information state to mean, roughly, the information stored internally by an agent, in this case a dialogue system. A dialogue move engine, or DME, updates the information state on the basis of observed dialogue moves and selects appropriate moves to be performed. Apart from proposing a general system architecture, the TRINDIKIT also specifies formats for defining information states, update rules, dialogue moves, and associated algorithms.

**License:** GPLv2

**Language:** Java, Prolog

**Last update:** 2013

**Documentation:** http://sourceforge.net/projects/trindikit/files/trindikit-doc/

**Url:** http://www.ling.gu.se/projekt/trindi/trindikit/about.html

**Developer:** University of Gothenburg



### Midiki
**Description:** Midiki, The MITRE Dialogue Toolkit, is a portable toolkit for building dialogue managers in Java. It implements the information-state model of dialogue as pioneered in Trindikit: a rule-based, theory-neutral, platform agnostic model. Most existing dialogue managers are not built from existing components; instead, they are knocked together by interface developers without input from linguists. The resulting interfaces are not flexible enough to handle conversations of moderate complexity, multiple modalities, or more than two participants, or to be adapted to new conversational tasks or domains without considerable effort.

**License:** other

**Language:** Java

**Last update:** 2005

**Documentation:** unknown (contact dev)

**Url:** http://midiki.sourceforge.net

**Developer:** Carl Burke



### PED
**Description:** a dialogue management system that uses a probabilistic nested belief model to choose dialogue strategies from a Bayesian game tree. A nested belief model is a representation of the beliefs of the speakers in the dialogue, including their beliefs about each other. PED constructs game trees to model the possible outcomes of the dialogue.

**License:** LGPLv2

**Language:** Prolog

**Last update:** 2007

**Documentation:** http://planeffdia.sourceforge.net/main/node22.html

**Url:** http://planeffdia.sourceforge.net/main/

**Developer:** http://mceleney.org.uk


### OwlSpeak
**Description:** an implementation of a dialogue manager in Java. It generates vxml documents on the fly after each turn and provides functionality for rule-based and statistical systems. OwlSpeak is based on the idea of having a genearl data storage for both the dialogue description and the dialogue state. This enables a very flexible architecture having the control being completly independent of the dialogue domain.

**License:** GPLv3

**Language:** Java

**Last update:** 2011

**Documentation:** unknown

**Url:** http://sourceforge.net/projects/owlspeak/files/?source=navbar

**Developer:** University of Ulm


### OpenDial
**Description:** a domain-independent toolkit for developing spoken dialogue systems. The primary focus of OpenDial is on robust and adaptive dialogue management. The toolkit relies on probabilistic rules to represent the internal models of the dialogue domain in a compact and human-readable format. The hybrid approach adopted by OpenDial makes it possible to learn dialogue models from relatively small amounts of data. Plugins to connect external components: MaryTTS, Sphinx, MaltParser, Stanford POS-tagger, Nao

**License:** MIT License

**Language:** Java

**Last update:** 2015

**Documentation:** http://www.opendial-toolkit.net/user-manual

**Url:** http://www.opendial-toolkit.net

**Developer:** https://www.mn.uio.no/ifi/english/research/groups/ltg/ 


### IrisTK
**Description:** IrisTK is a Java-based framework for developing dialogue systems. It works well for just spoken interaction, but it is especially designed to handle multi-modal and situated (human-robot) interaction. IrisTK provides a statechart-based framework for defining the flow of the interaction called IrisFlow. Statecharts are similar to finite state machines (FSM), but they are more flexible.

**License:** GPLv3

**Language:** Java

**Last update:** 2015

**Documentation:** http://www.iristk.net/at_a_glance.html

**Url:** http://www.iristk.net/index.html

**Developer:** http://www.speech.kth.se/~gabriel/

_I(Kata) will take this._


### InproTK
**Description:** an Incremental Spoken Dialogue Processing Toolkit, that is, a toolkit to help you build dialogue systems that listen and talk incrementally, allowing for advanced interactional behaviour.

**License:** GPL

**Language:** Java, Perl, Python

**Last update:** 2015

**Documentation:** http://inprotk.sourceforge.net/javadoc/

**Url:** http://www.dsg-bielefeld.de/dsg_wp/intro-to-inprotk/

**Developer:** University of Potsdam

### Rivr
**Description:** a lightweight open-source dialogue engine enabling Java developers to easily create enterprise-grade VoiceXML applications. Support for all VoiceXML primitives including DTMF, speech rec, TTS, recordings, subdialogs, objects, scripts, transfers. 

**License:** Apache 2

**Language:** Java

**Last update:** 2015

**Documentation:** https://github.com/nuecho/rivr/#overview

**Url:** http://rivr.nuecho.com

**Developer:** http://rivr.nuecho.com/contact/
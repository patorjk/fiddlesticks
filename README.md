# fiddlesticks (Comic Relief modification)

This repo is just a more in-depth look at customizing a font since the font I showed in the video (fiddlesticks) was a little more complex than [the guide](https://pixelambacht.nl/2015/sans-bullshit-sans/) I discussed. For the most part things are the same, but there are a few extra things I had to do to make things work. However, you'll probably want to look through that guide before reading this.

## Creating and trying out a font

The files in this repo are ttx files, which can be compiled into ttf files using the ttx command line program. If you're on a mac, you can do:

```
brew install fonttools
```

Windows:

```
pip install fonttools
```

Then run this command to make a font:

```
ttx font_name_here.ttx
```

I've been using [this tool](https://testmyfonts.com/) to test fonts as I go.

## What was involved in customizing the font

I wanted to create a font where I typed a word like "fuck" and it was replaced with a different word, "fiddlesticks". 

1) The first step is to add some new glyphs:

```
<GlyphID id="602" name="fuck.lc"/>
<GlyphID id="603" name="fuck.title"/>
<GlyphID id="604" name="fuck.uc"/>
<GlyphID id="605" name="shit.lc"/>
<GlyphID id="606" name="shit.title"/>
<GlyphID id="607" name="shit.uc"/>
```

2) Next step was to set their metrics. Since these are just placeholders that get replaced, these can be 0.

```
<mtx name="fuck.lc" width="0" lsb="0"/>
<mtx name="fuck.title" width="0" lsb="0"/>
<mtx name="fuck.uc" width="0" lsb="0"/>

...

<mtx name="shit.lc" width="0" lsb="0"/>
<mtx name="shit.title" width="0" lsb="0"/>
<mtx name="shit.uc" width="0" lsb="0"/>
```

3) We define our "new" glyphs. These can be empty because we just replace them with other characters with the GSUB rules.

```
<TTGlyph name="fuck.lc"/>
<TTGlyph name="fuck.title"/>
<TTGlyph name="fuck.uc"/>

...

<TTGlyph name="shit.lc"/>
<TTGlyph name="shit.title"/>
<TTGlyph name="shit.uc"/>
```

4) Next thing to do is to update the font name. This is a good practice and some licenses require it.

5) Update the GSUB table. What we do here is create 3 new lookup rules:
* Collapse certain characters into a specific glyph.
* Expand this specific glyph (one of our made-up ones) into a set of letters.
* Make sure replacement works while typing.

Then we wire these rules into a Feature, and hook this Feature into the writing systems used by this font. I had some help from an LLM to get this working correctly, though for the most part it's pretty straightforward. If you want to create your own word substitutions you should be able to follow the same pattern, and this pattern should work for other fonts (though be sure to check the licenses).

```
  <GSUB>
    <Version value="0x00010000"/>
    <ScriptList>
      <!-- ScriptCount=2 -->
      <!--
      What's going on here:
      - If using the default language, use Feature 0. 
      - If using Lithuanian or Romanian, also use Feature 0 (these are in the regular font's XML)
      - FeatureRecord 0 is defined below, it invokes Lookup rules 2, 3 and 4
      - Lookup rules 2 and 3 handle replacing the bad words
      - Lookup rule 4 makes the replacements work while typing
      -->
      <ScriptRecord index="0">
        <ScriptTag value="DFLT"/>
        <Script>
          <DefaultLangSys>
            <ReqFeatureIndex value="65535"/> <!-- means no required feature, this is standard -->
            <!-- FeatureCount=1 -->
            <FeatureIndex index="0" value="0"/>
          </DefaultLangSys>
          <!-- LangSysCount=0 -->
        </Script>
      </ScriptRecord>
      <ScriptRecord index="1">
        <ScriptTag value="latn"/>
        <Script>
          <DefaultLangSys>
            <ReqFeatureIndex value="65535"/>
            <!-- FeatureCount=1 -->
            <FeatureIndex index="0" value="0"/>
          </DefaultLangSys>
          <!-- LangSysCount=2 -->
          <LangSysRecord index="0">
            <LangSysTag value="LTH "/>
            <LangSys>
              <ReqFeatureIndex value="65535"/>
              <!-- FeatureCount=2 -->
              <FeatureIndex index="0" value="0"/>
              <FeatureIndex index="1" value="1"/>
            </LangSys>
          </LangSysRecord>
          <LangSysRecord index="1">
            <LangSysTag value="ROM "/>
            <LangSys>
              <ReqFeatureIndex value="65535"/>
              <!-- FeatureCount=2 -->
              <FeatureIndex index="0" value="0"/>
              <FeatureIndex index="1" value="2"/>
            </LangSys>
          </LangSysRecord>
        </Script>
      </ScriptRecord>
    </ScriptList>
    <FeatureList>
      <!-- FeatureCount=3 -->
      <FeatureRecord index="0">
        <FeatureTag value="liga"/>
        <Feature>
          <!-- LookupCount=3 -->
          <LookupListIndex index="0" value="2"/>
          <LookupListIndex index="1" value="3"/>
          <LookupListIndex index="2" value="4"/>
        </Feature>
      </FeatureRecord>
      <FeatureRecord index="1">
        <FeatureTag value="locl"/>
        <Feature>
          <!-- LookupCount=1 -->
          <LookupListIndex index="0" value="0"/>
        </Feature>
      </FeatureRecord>
      <FeatureRecord index="2">
        <FeatureTag value="locl"/>
        <Feature>
          <!-- LookupCount=1 -->
          <LookupListIndex index="0" value="1"/>
        </Feature>
      </FeatureRecord>
    </FeatureList>
    <LookupList>
      <!-- LookupCount=5 -->
      <Lookup index="0">
        <LookupType value="1"/>
        <LookupFlag value="0"/>
        <!-- SubTableCount=1 -->
        <SingleSubst index="0">
          <Substitution in="iacute" out="dottediacute"/>
        </SingleSubst>
      </Lookup>
      <Lookup index="1">
        <LookupType value="1"/>
        <LookupFlag value="0"/>
        <!-- SubTableCount=1 -->
        <SingleSubst index="0">
          <Substitution in="Scedilla" out="Scommaaccent"/>
          <Substitution in="Tcedilla" out="Tcommaaccent"/>
          <Substitution in="scedilla" out="scommaaccent"/>
          <Substitution in="tcedilla" out="tcommaaccent"/>
        </SingleSubst>
      </Lookup>
      <Lookup index="2">
        <LookupType value="4"/> <!-- 4 means ligature substitution -->
        <LookupFlag value="0"/> <!-- 0 means look at every glyph and make sure they're adjacent when doing the match -->
        <!-- SubTableCount=1 -->
        <LigatureSubst index="0">
          <LigatureSet glyph="F">
            <Ligature components="u,c,k" glyph="fuck.title"/>
            <Ligature components="u,c,K" glyph="fuck.title"/>
            <Ligature components="u,C,k" glyph="fuck.title"/>
            <Ligature components="u,C,K" glyph="fuck.title"/>
            <Ligature components="U,c,k" glyph="fuck.title"/>
            <Ligature components="U,c,K" glyph="fuck.title"/>
            <Ligature components="U,C,k" glyph="fuck.title"/>
            <Ligature components="U,C,K" glyph="fuck.uc"/>
          </LigatureSet>
          <LigatureSet glyph="S">
            <Ligature components="h,i,t" glyph="shit.title"/>
            <Ligature components="h,i,T" glyph="shit.title"/>
            <Ligature components="h,I,t" glyph="shit.title"/>
            <Ligature components="h,I,T" glyph="shit.title"/>
            <Ligature components="H,i,t" glyph="shit.title"/>
            <Ligature components="H,i,T" glyph="shit.title"/>
            <Ligature components="H,I,t" glyph="shit.title"/>
            <Ligature components="H,I,T" glyph="shit.uc"/>
          </LigatureSet>
          <LigatureSet glyph="f">
            <Ligature components="u,c,k" glyph="fuck.lc"/>
            <Ligature components="u,c,K" glyph="fuck.lc"/>
            <Ligature components="u,C,k" glyph="fuck.lc"/>
            <Ligature components="u,C,K" glyph="fuck.lc"/>
            <Ligature components="U,c,k" glyph="fuck.lc"/>
            <Ligature components="U,c,K" glyph="fuck.lc"/>
            <Ligature components="U,C,k" glyph="fuck.lc"/>
            <Ligature components="U,C,K" glyph="fuck.lc"/>
          </LigatureSet>
          <LigatureSet glyph="s">
            <Ligature components="h,i,t" glyph="shit.lc"/>
            <Ligature components="h,i,T" glyph="shit.lc"/>
            <Ligature components="h,I,t" glyph="shit.lc"/>
            <Ligature components="h,I,T" glyph="shit.lc"/>
            <Ligature components="H,i,t" glyph="shit.lc"/>
            <Ligature components="H,i,T" glyph="shit.lc"/>
            <Ligature components="H,I,t" glyph="shit.lc"/>
            <Ligature components="H,I,T" glyph="shit.lc"/>
          </LigatureSet>
        </LigatureSubst>
      </Lookup>
      <Lookup index="3">
        <LookupType value="2"/> <!-- 2 means 1 glyph in, many out -->
        <LookupFlag value="0"/>
        <!-- SubTableCount=1 -->
        <MultipleSubst index="0">
          <Substitution in="fuck.lc" out="f,i,d,d,l,e,s,t,i,c,k,s"/>
          <Substitution in="fuck.title" out="F,i,d,d,l,e,s,t,i,c,k,s"/>
          <Substitution in="fuck.uc" out="F,I,D,D,L,E,S,T,I,C,K,S"/>
          <Substitution in="shit.lc" out="s,h,o,o,t"/>
          <Substitution in="shit.title" out="S,h,o,o,t"/>
          <Substitution in="shit.uc" out="S,H,O,O,T"/>
        </MultipleSubst>
      </Lookup>
      <Lookup index="4">
        <LookupType value="6"/> <!-- 6 is "chaining context" and means match a glyph only when certain glyphs surround it -->
        <LookupFlag value="0"/>
        <!--
        This lookup replaces nothing. It matches "any glyph, followed by one of the letters below". Its purpose is
        to mark those letters as tied to the glyph before them, so a browser correctly renders the replacement
        while typing.
        -->
        <!-- SubTableCount=1 -->
        <ChainContextSubst index="0" Format="2">
          <Coverage>
            <Glyph value="C"/>
            <Glyph value="F"/>
            <Glyph value="H"/>
            <Glyph value="I"/>
            <Glyph value="K"/>
            <Glyph value="S"/>
            <Glyph value="T"/>
            <Glyph value="U"/>
            <Glyph value="c"/>
            <Glyph value="f"/>
            <Glyph value="h"/>
            <Glyph value="i"/>
            <Glyph value="k"/>
            <Glyph value="s"/>
            <Glyph value="t"/>
            <Glyph value="u"/>
          </Coverage>
          <!-- The class lists are empty, which puts every glyph in class 0 -->
          <BacktrackClassDef>
          </BacktrackClassDef>
          <InputClassDef>
          </InputClassDef>
          <LookAheadClassDef>
          </LookAheadClassDef>
          <!-- ChainSubClassSetCount=1 -->
          <ChainSubClassSet index="0">
            <!-- ChainSubClassRuleCount=1 -->
            <ChainSubClassRule index="0">
              <!-- BacktrackGlyphCount=1 -->
              <Backtrack index="0" value="0"/> <!-- preceded by one glyph of class 0, i.e. any glyph -->
              <!-- InputGlyphCount=1 -->
              <!-- LookAheadGlyphCount=0 -->
              <!-- SubstCount=0 -->
            </ChainSubClassRule>
          </ChainSubClassSet>
        </ChainContextSubst>
      </Lookup>
    </LookupList>
  </GSUB>
```

## Licensing

I modified the [Comic Relief](https://github.com/loudifier/Comic-Relief) font. It's licensed under [SIL Open Font License, Version 1.1](https://openfontlicense.org) and I've included its license in this repo. Any font created from it goes under the same license. You can diff it with fiddlesticks to see the differences. There are only 200 or so different lines between the two (out of a 28k line file).

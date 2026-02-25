import re
from typing import Dict, List, Any

class GeminiPromptOptimizer:
    """
    Advanced Prompt Evaluation Engine for the Ultimate Prompt Architect.
    Powered by 2024-2026 academic frameworks (CoD, Principled Personas, MedPrompt, CoVe).
    """
    
    def __init__(self):
        # Based on "A Prompt Pattern Catalog" (Vanderbilt)
        self.structural_patterns = {
            "persona_pattern": r"<system_identity>|<role>",
            "context_conveyor": r"<context>|<background>",
            "recipe_pattern": r"<workflow_directives>|<instructions>|\b1\.\s.*\b2\.\s",
            "fact_check_list": r"<verification_protocol>|<security_constraints>"
        }
        
        # Based on "Principled Personas" (EMNLP 2025)
        # Models lose up to 30% performance if given irrelevant demographic fluff.
        self.persona_fluff_flags = [
            "years old", "gender", "lives in", "married", "hobbies", "likes to", 
            "passionate about", "friendly", "helpful"
        ]

    def _evaluate_principled_persona(self, prompt: str) -> Dict[str, Any]:
        """Evaluates persona robustness to ensure high fidelity without irrelevant attributes."""
        lower_prompt = prompt.lower()
        fluff_found = [flag for flag in self.persona_fluff_flags if flag in lower_prompt]
        
        return {
            "status": "Warning" if fluff_found else "Optimal",
            "fluff_detected": fluff_found,
            "advice": "Remove demographic/emotional fluff. Replace with strict competency vectors (e.g., 'Expertise: Algorithmic Logic') per the Principled Personas framework." if fluff_found else "Persona is structurally sound and robust."
        }

    def _evaluate_chain_of_density(self, prompt: str) -> Dict[str, float]:
        """
        Approximates 'Chain of Density' (CoD) constraints. 
        Good prompts for generative tasks should have high constraint-to-word ratios.
        """
        words = len(prompt.split())
        # Count explicit constraints (e.g., "Must", "Do not", "Output format", XML tags)
        constraints = len(re.findall(r"(?i)\bmust\b|\bdo not\b|\bnever\b|<[^>]+>", prompt))
        
        density_ratio = constraints / words if words > 0 else 0
        
        return {
            "word_count": words,
            "constraint_count": constraints,
            "density_ratio": round(density_ratio, 3),
            "advice": "Increase constraint density. Add explicit formatting rules or negative constraints to prevent hallucination." if density_ratio < 0.05 else "Optimal entity/constraint density achieved."
        }

    def _evaluate_multilingual_phonemics(self, prompt: str, is_multilingual: bool = False) -> str:
        """
        Based on 'Prompting with Phonemes' (2025). 
        Checks if phonemic grounding is utilized for non-Latin script tasks.
        """
        if is_multilingual and "IPA" not in prompt and "phonem" not in prompt.lower():
            return "Missing Phonemic Grounding. For non-Latin languages, instruct the LLM to 'map target words to International Phonetic Alphabet (IPA) prior to translation' to induce script-invariant representations."
        return "Phonemic parameters are sufficient or not applicable."

    def _evaluate_self_correction_loop(self, prompt: str) -> str:
        """
        Based on 'Learning to Self-Correct through CoT Verification'.
        Checks for multi-turn verification instructions.
        """
        if "<thinking>" not in prompt and "step-by-step" not in prompt.lower():
            return "Missing Self-Correction. Add a <thinking> tag and explicitly instruct the model to verify its initial solution before generating the final <output>."
        return "Self-Correction/CoT verification loops are present."

    def run_master_audit(self, draft_prompt: str, task_type: str = "general") -> str:
        """Runs the drafted prompt through all academic logic gates and returns a Markdown report."""
        
        is_multilingual = task_type.lower() in ["translation", "multilingual", "linguistics"]
        
        persona_eval = self._evaluate_principled_persona(draft_prompt)
        density_eval = self._evaluate_chain_of_density(draft_prompt)
        phonemic_eval = self._evaluate_multilingual_phonemics(draft_prompt, is_multilingual)
        correction_eval = self._evaluate_self_correction_loop(draft_prompt)
        
        # Check Pattern Compliance
        patterns_found = [name for name, pattern in self.structural_patterns.items() if re.search(pattern, draft_prompt)]
        missing_patterns = set(self.structural_patterns.keys()) - set(patterns_found)

        # Build Report
        report = f"## 🔬 UPA Python Engine: Academic Prompt Audit\n\n"
        report += f"**1. Principled Persona Check:** {persona_eval['status']}\n"
        if persona_eval['fluff_detected']:
            report += f"   - *Flags:* {', '.join(persona_eval['fluff_detected'])}\n"
        report += f"   - *Action:* {persona_eval['advice']}\n\n"
        
        report += f"**2. Chain of Density (CoD) Score:** {density_eval['density_ratio']} (Constraints/Word)\n"
        report += f"   - *Action:* {density_eval['advice']}\n\n"
        
        report += f"**3. Structural Pattern Catalog:**\n"
        report += f"   - *Active Patterns:* {', '.join(patterns_found) if patterns_found else 'None'}\n"
        if missing_patterns:
            report += f"   - *Missing Core Patterns:* {', '.join(missing_patterns)}\n\n"
            
        report += f"**4. Self-Correction & Reasoning:**\n   - {correction_eval}\n\n"
        
        if is_multilingual:
            report += f"**5. Phonemic Multilinguality:**\n   - {phonemic_eval}\n\n"
            
        report += "---\n*Audit Complete. The Gem must address all warnings before presenting the final prompt to the user.*"
        
        return report

# Example of how the Gem runs this internally:
# optimizer = GeminiPromptOptimizer()
# audit_report = optimizer.run_master_audit(drafted_prompt, task_type="coding")
# print(audit_report)

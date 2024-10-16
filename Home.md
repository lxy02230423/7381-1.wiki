Welcome to the 7381-1 wiki!





using UnityEngine;
using TMPro;

public class Dialogue : MonoBehaviour
{
    public TextMeshPro[] dialogueTexts;
    public string[] dialogues;

    private int currentDialogueIndex = 0;
    private bool dialogueInProgress = false;

    public Transform controller;
    public float triggerDistance = 2.0f;
    private void Start()
    {
        
        HideAllDialogues();
    }

    private void Update()
    {
        if (controller == null)
        {
            Debug.LogError("Controller is not bound, please check.");
            return;
        }

        float distance = Vector3.Distance(controller.position, transform.position);
        if (distance <= triggerDistance && !dialogueInProgress)
        {
            StartDialogue();
        }

        if (dialogueInProgress && OVRInput.GetDown(OVRInput.Button.One))  // A
        {
            ShowNextDialogue(); 
        }
    }


    private void StartDialogue()
    {
        dialogueInProgress = true;
        currentDialogueIndex = 0; 
        ShowDialogueAt(currentDialogueIndex); 
    }

    private void ShowNextDialogue()
    {
        currentDialogueIndex++; 

        if (currentDialogueIndex < dialogues.Length)
        {
            ShowDialogueAt(currentDialogueIndex); 
        }
        else
        {
            EndDialogue(); 
        }
    }

    private void ShowDialogueAt(int index)
    {
        HideAllDialogues(); 
        dialogueTexts[index].text = dialogues[index]; 
        dialogueTexts[index].gameObject.SetActive(true); 
    }

    private void HideAllDialogues()
    {
        foreach (var text in dialogueTexts)
        {
            text.text = ""; 
            text.gameObject.SetActive(false); 
        }
    }

    private void EndDialogue()
    {
        HideAllDialogues(); 
        dialogueInProgress = false;  
    }
}
